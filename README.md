# xmip-core-transport-wireless-hart

WirelessHART (IEC 62591) transport: the HART (Highway Addressable Remote
Transducer) command set over IEEE 802.15.4 radios, spoken as a gateway. A
Send Location writes each Message to a device in chunks, through the
device-specific commands the hart technology defines; a Receive Location
takes each variable a device publishes as a Stream. A technology of
[xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A send gathers the Message and writes it a chunk per request
(`MAX_CHUNK`), to the Location's `nickname` or to the one a target names in
hexadecimal digits, `whart://wpan0/0002`, read by `codec::hex::number`. A
receive takes the next packet on the radio from any device, its first
command's data the Stream, and names it
`whart://<radio>/<nickname>?command=<n>&asn=<slot>`. `read_stream` reads
back a Stream a device holds; the loopback's far end uses it.

## The radio

The radio is the transport capability's `ieee802154::Radio`. IEC 62591's
DLPDU (data link protocol data unit) header is the 802.15.4 MAC (medium
access control) header — the network identifier its PAN (personal area
network), the nicknames its short addresses — and its CRC the MAC's check
sequence, so both are the radio's: this crate hands it the DLPDU specifier,
the network packet and the MIC (message integrity code, `src/dlpdu.rs`), to
the device's nickname, and takes the answer back with the nickname that
sent it (ADR-0051, amendment 2026-11-27). A Location's address names the
radio:

- **an interface of Linux's kernel**, `whart://wpan0`, an `AF_IEEE802154`
  datagram socket bound to the interface's own PAN and short address
  (`net::ieee802154::Interface`), which asks for no `CAP_NET_RAW`: the
  gateway is the interface's short address, and the Location's `network`
  must be its PAN; another is refused, naming both. Elsewhere, and on a
  Linux whose kernel carries no 802.15.4 sockets, it is refused in words,
  so `xmip-service` links WirelessHART on Linux alone;
- **`loopback`**, a device on an in-process superframe
  (`loopback::LoopbackRadio`), the gateway at the well-known `0xF981`.

The device is `loopback::OnTheAir` on either: what a gateway sends it in an
up slot it answers in the next down slot, the slots its own count. Proven
through a node on Linux's two virtual radios, `mac802154_hwsim`'s `wpan0`
and `wpan1`, by the estate's service test (`aired.rs`), the device on the
far interface answering every request until it holds the Stream. The
kernel's MAC sends when the air is clear, with no slot, no channel hopping
and no network clock, so the TDMA (time-division multiple access) timing is
not proven (open problem 233).

## Acknowledgement

Acceptance is at-most-once here. A receive takes what a device publishes, and
published data is answered by nobody above the link layer, whose
acknowledgement the slot already carried before the gateway read it: nobody
is left to tell how the receive cycle ended. Each published variable arrives
whole.

## Security

- **The wire.** On the air unprotected both ways: the DLPDU's MIC and the
  network layer's session MIC go out as zeros, this crate holding no key
  (`src/dlpdu.rs`, `src/npdu.rs`). A receive hands the identity gates the
  sending device's nickname, which nothing proves.
- **What it presents.** Nothing; naming a `secret` refuses the Location as
  the node starts.
- **Not spoken yet.** WirelessHART's network and session keys, the
  AES-CCM* MICs computed under them, and joining a network manager for them
  (open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `whart`, which
`Configured` reads; the crate builds with its `declaration` feature alone,
as the capability's guide says:
[The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration).
`TIMEOUT`, the gateway's default wait, is declared there too.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `network` | both | required | the mesh's network identifier; on an interface, its PAN |
| `nickname` | both | required | the device's nickname |
| `timeout` | both | 1 second | the wait for a device's answer |

## Not built yet

- A Receive Location takes every device's packets, not only its `nickname`'s (open problem 311).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
