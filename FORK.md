# Why this fork exists

This is upstream tailscale.com at commit `cd34d441b` (v1.103.0-pre) plus a
small patch series (about 260 added lines across 8 Go files, two of them
tests, all enumerated below), on branch `teraplane`. It exists for one
reason: **Teraplane** (a userspace Go forwarding plane,
github.com/atoonk/teraplane) terminates Tailscale entirely inside its own
dataplane, and upstream exposes a seam for only half of that.

Tailscale's `tsnet.Server.Tun` field already lets an embedder supply the
device that carries DECRYPTED packets. That is supported, upstream, untouched
here. But the ENCRYPTED packets (the WireGuard/disco UDP to and from peers)
always ride a kernel UDP socket, with no way to substitute it. For a router
whose entire point is that packets never enter the kernel network stack, that
kernel socket is the last kernel dependency in the datapath, and on a NIC the
dataplane also taps, the router reads back its own ciphertext as foreign
traffic. The fork removes that last dependency.

Measured effect of the whole integration, against stock tailscaled on the
same machine:

- Small packets: one router forwards 20 million packets per second through
  the tunnel, where tailscaled forwards about 127,000.
- Large transfers through a 10G receiver are about the same either way,
  roughly 8 Gbit/s. The receiver's link is the limit, not the router.
- On a 100G LAN, with real, unmodified Tailscale clients: 73 Gbit/s of
  aggregate forwarding, against about 12.5 Gbit/s.

The published figures and how they were measured are at
https://teraplane.mintlify.app/configuration/tailscale.

## Patch 1: `PacketListener` on tsnet.Server and wgengine.Config

Files: `tsnet/tsnet.go` (+13/-2), `wgengine/userspace.go` (+12).

Adds one optional field at each layer and passes it down:

    tsnet.Server.PacketListener        (the embedder-facing knob)
      -> wgengine.Config.PacketListener  (the hop tsnet uses to build the engine)
        -> magicsock.Options.TestOnlyPacketListener  (the existing seam)

Why every layer is required:

- `magicsock` owns the UDP sockets and ALREADY has the seam
  (`Options.TestOnlyPacketListener`, consulted by its `listenPacket` for the
  udp4/udp6 binds). Zero magicsock lines are changed.
- `wgengine.Config` is the only way tsnet constructs magicsock; without the
  field there, nothing an embedder can reach connects to that seam.
- `tsnet.Server` is the supported embedding API (registration, netmap, DERP,
  key rotation, state, route approval all come with it). The alternative to
  this field is abandoning tsnet and reimplementing its control-plane setup
  against raw wgengine, which is a far larger and far more fragile fork.

`nil` means exactly upstream behavior: the ordinary kernel socket. Teraplane
sets it to a listener whose conns are backed by its dataplane (a claimed UDP
port on ingress, its forwarding graph on egress).

Known fragility, on purpose: the final assignment rides an upstream field
named `TestOnlyPacketListener`. It is the only existing seam; blessing a
production-named field is upstream's call, not a fork's. If upstream renames
or removes the hook, the rebase fails loudly at that line, which is the
desired failure mode. A proper upstream submission would propose a supported
field (precedent: `tsnet.Server.Tun` is exactly this class of seam) plus a
tsnet test with a fake listener.

## Patch 2: `net/batching` honors a conn that already batches

File: `net/batching/conn_linux.go` (+5).

`TryUpgradeToConn` upgraded only `*net.UDPConn` to batched i/o. Any other
transport, including one that implements `batching.Conn` natively, silently
fell back to one datagram per read and per write. For Teraplane's transport
that fallback cost 26% at four flows and 15% at eight (wireguard-go hands
sends in batches of up to 128; unbatched, each was a separate queue handoff).
The patch returns an already-batching conn as-is.

This is the upstreamable half, useful to anyone with a custom transport. A
submission should also: hoist the check above the platform/old-kernel gates
(those exist for the kernel-socket upgrade, not for a conn that already
batches), mirror it in `conn_default.go` so non-Linux behaves the same,
document that `batchSize` is advisory for an already-batching conn, and add a
passthrough test.

## Patch 3: one receive goroutine per transport shard

Files: `wgengine/magicsock/magicsock.go`, `wgengine/magicsock/rebinding_conn.go`
(+ test).

Upstream drains each family's UDP socket with ONE `ReceiveFunc` goroutine,
which is a single-core ceiling on a many-core box: measured on a 48-core
router, 21.6M of 30.4M offered packets per second were dropped while the box
sat mostly idle. If the underlying conn reports `RxShards() > 1` (Teraplane's
dataplane transport does; a kernel socket reports 1, keeping upstream
behavior), `connBind.Open` starts one receive goroutine per shard, each
reading its own queue via `ReadBatchShard`.

Notes an upstream submission would need: only shard 0 carries the
`health.ReceiveFuncStats` item (the stats type is a single Enter/Exit slot,
so shards sharing one would corrupt liveness state); shards past 0 therefore
get their own exit-error log line so a dying shard is never silent. After a
rebind to a non-sharded conn, all shard goroutines fall through to the plain
`ReadBatch`, which serializes on the conn's read mutex: correct, just no
longer parallel.

## Patch 4: `SetWGKeypairFunc`, observing transport keypairs

Files: `wgengine/userspace.go` (plumbing to wireguard-go's
`device.SetKeypairFunc`).

The seam that makes an external inline-decrypt fast path possible: the
embedder is told when a transport keypair is established, promoted, or
retired, and receives the `*device.Keypair` so it can maintain its own
index->keypair table. All safety obligations live in the wireguard-go fork
(github.com/atoonk/teraplane-wireguard-go): keypairs handed to an observer are
marked shared BEFORE they are reachable by the receive path, and replay
validation serializes on a per-keypair mutex from then on. This patch is
plumbing only; it holds no key material and adds no crypto.

## Patch 5: shed bulk DERP traffic before it is cloned, never handshakes

Files: `wgengine/magicsock/magicsock.go` (`sendAddr`),
`wgengine/magicsock/teraplane_derpshed_test.go`.

When a peer's direct path lapses while a dataplane is forwarding at millions
of packets per second, all of that traffic is redirected at the relay. The
relay's write channel fills instantly, and upstream then allocates a copy of
every packet (`bytes.Clone`) only to drop it moments later. At dataplane
rates those doomed copies are a garbage-collection storm measured wedging the
very send loops that must stay live for the direct path to recover: a
total forwarding collapse (15k pps delivered out of 11.6M offered), and a
measured 20% delivered-rate loss near the router's capacity even with
path-recovery working.

The patch drops a bulk packet BEFORE the copy when the relay channel is
already full. The outcome for that packet is identical to upstream (it was
about to be dropped); only the allocation is avoided.

The guard is on the WireGuard message TYPE, deliberately not on packet size:
only transport (data) messages are ever shed. Handshake initiations,
responses, and cookie replies always get through, because they are exactly
what a relay-only peer needs to rekey and recover; bulk data at these rates
is often SMALL (a 20-byte inner packet is an ~88-byte datagram), so a size
threshold would exempt precisely the traffic the shed exists for -- that
variant measured a 20% regression and is why the type check is load-bearing.
Pinned by `TestDerpShedNeverDropsWireGuardHandshakes`. Setting
`TS_DEBUG_DERP_KEEP_BULK=1` restores upstream behavior.

This is the fork's only relay-path change; it does not otherwise alter DERP
behavior, ordering, or delivery.

## Fix: closing a `tsnet.Server` whose start failed

File: `tsnet/tsnet.go` (+6/-1).

`Server.Close` dereferenced `s.sys`, which is assigned partway through
`start()`. Closing a server whose start failed early (no state directory
derivable, for one) panicked. The fix is a nil check, like the checks on the
fields above it. It does not depend on the patches above and could go
upstream as it stands.

## Maintenance

- Consumed by Teraplane (github.com/atoonk/teraplane) as the published module
  `github.com/atoonk/teraplane-tailscale` (branch `teraplane`), pinned by
  pseudo-version. The patches are also carried inside that repo
  (`third_party/tailscale-patches/`, format-patch form), so this fork is
  reproducible from any clean upstream checkout:
  `git checkout cd34d441b && git am third_party/tailscale-patches/*.patch`.
  The patch record must be re-exported from this branch's HEAD after every
  change here; an out-of-date record silently rebuilds an older fork.
- Upgrade policy: rebase this branch onto each upstream release the
  integration tracks (never merge), re-run Teraplane's tsconn/engine tests
  and the hardware benchmark, then re-export the patch files.
- Every patch site carries a `TERAPLANE FORK` or `Teraplane patch` comment,
  so `grep -rniE "teraplane (patch|fork)"` enumerates the fork's full code
  surface.
