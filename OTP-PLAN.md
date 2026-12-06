# One-time-pad hybrid mode for wireguard-go: plan

Status: plan, not yet implemented. Branch: `otp-hybrid`.

This fork adds a one-time-pad (OTP) layer to wireguard-go. Two peers hold an
identical copy of random pad material on a file or device. Every data packet
is XORed with pad bytes that are never used again, and authenticated with a
one-time MAC keyed from the pad. The normal WireGuard handshake and
ChaCha20-Poly1305 stay in place underneath.

## Decisions

| Topic | Decision |
|---|---|
| Codebase | wireguard-go |
| Handshake | Hybrid: the normal WireGuard handshake and ChaCha20-Poly1305 stay, OTP is layered on top |
| Integrity | One-time Poly1305 MAC, keyed with 32 fresh pad bytes per packet |
| Pad split | One identical pad on both sides, with a configurable split between directions |
| Exhaustion | Per-peer setting: fail closed (default) or fall back to plain WireGuard |
| Erasure | Off by default, can be enabled |
| Layout | Pad directory of numbered files per peer |

## Packet design

- **Layering:** the plaintext is XORed with pad bytes and tagged with the
  one-time MAC, then the result is sealed by the normal WireGuard cipher. The
  pad ID and offset are therefore hidden from observers, and junk is rejected
  before any pad is read.
- **Position sync:** every packet carries an explicit pad ID (8 bytes) and
  byte offset (8 bytes). Lost or reordered packets need no resynchronisation,
  and consumption is byte-exact rather than fixed slots per packet.
- **Cost per packet:** 32 bytes on the wire (ID, offset, 16-byte tag), so the
  tunnel MTU drops from 1420 to 1388. Pad use is payload length plus 32 bytes.
- **Keepalives:** authenticated too, at 32 pad bytes each (about 110 KB per
  day at a 25-second interval).
- **Replay protection:** the receiver tracks which offset ranges it has
  already accepted and refuses any packet touching a used range or lying
  outside the sender's region. This holds even if the traditional layer is
  broken.
- **Packet type:** OTP data uses a new message type. In fail-closed mode,
  plain data packets are rejected; in fallback mode they are accepted, which
  is the weaker setting by nature.

Inner layout of an OTP data packet, before the WireGuard cipher seals it:

```
pad ID (8) | pad offset (8) | payload XOR pad (n) | one-time Poly1305 tag (16)
```

The 32-byte MAC key is taken from the pad at `offset`, the XOR stream from
`offset + 32`. The tag covers the pad ID, the offset and the XORed payload.

## Pad storage and chunks

- **File format:** a 4 KiB header (magic, pad ID, sequence number, length,
  split point) followed by random bytes. The same format works on a regular
  file or written directly to a raw device.
- **Mounting:** no filesystem is required. A pad directory holds files or
  symlinks to block devices, referenced by stable paths such as
  `/dev/disk/by-id/...` or `/dev/disk/by-partlabel/...`.
- **Who gets which part:** the peer with the lower WireGuard public key sends
  from the first region, the other from the second. The split ratio lives in
  the pad header, so both copies always agree.
- **Chunks are reservation units, not packets:** before using pad bytes, the
  sender durably records a cursor 1 MiB ahead (configurable), then serves
  packets from that chunk held in locked memory. After a crash it resumes at
  the recorded cursor, wasting at most one chunk and never reusing a byte.
- **Where the cursor lives:** in the pad's own header by default, written
  atomically to alternating slots. This matters on Alpine in diskless mode: a
  cursor kept in RAM or the `lbu` overlay would rewind on reboot and reuse
  pad. A separate state path is available for read-only media.
- **No implicit state:** the daemon refuses a pad whose state is missing.
  Only an explicit `wg-otp init` creates it.
- **Rotation:** pads are used in sequence order. The directory is rescanned
  periodically and on exhaustion, so new pads can be added on both sides
  without a restart.
- **Erasure (opt-in):** consumed ranges are zeroed in batches on both sender
  and receiver.

## Configuration and tools

- **Per-peer settings:** pad directory, exhaustion mode (`fail` or
  `fallback`), erase on or off. Planned as a small file such as
  `/etc/wireguard/wg0.otp.conf` read at startup, plus matching keys on the
  control socket for runtime changes.
- **Unlisted peers:** a peer with no OTP entry is refused unless it is
  explicitly marked as plain WireGuard, so there is no unprotected window at
  startup.
- **`wg-otp` CLI:** `genpad` (size, split, entropy source), `init`, and
  `status` (remaining pad per direction, low-pad warnings at 10% and 1%).

## Implementation steps

1. Add a new `otp` package: pad format, pad directory, crash-safe allocator,
   replay tracker, one-time MAC.
2. Hook it into the send and receive paths, peer state and control interface
   in `device/`.
3. Add the `wg-otp` command and documentation.
4. Test: unit tests, and the in-memory two-device tests extended for loss,
   reorder, replay, crash-resume, exhaustion and rotation. A real
   two-namespace tunnel test where TUN devices are available.
5. Build a static binary for Alpine.

## Limits

- **Pad budget:** 1 GiB of pad carries a little under 1 GiB of traffic in
  total. A steady 1 Mbit/s uses about 10.8 GB per day.
- **Randomness:** a pad generated from `/dev/urandom` is the output of a
  cipher-based generator, so it is not a true one-time pad. The real property
  needs a hardware entropy source; `genpad` accepts any source.
- **What stays traditional:** peer identity, the handshake and traffic
  metadata. The payload's secrecy and integrity are what the pad protects.
- **Compatibility:** OTP-enabled peers cannot talk to standard WireGuard
  peers.
