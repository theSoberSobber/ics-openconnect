# CSTP per-packet metadata (app attribution)

Goal: every packet entering the tunnel carries the identity of the Android app
that sent it, without touching the IP packet contents and without leaking that
identity to the far end of the connection.

Status: **design + codec implemented (branch `cstp-tlv`); client integration and
the ocserv strip are the next step.** The EDNS0 approach on branch
`dns-edns-attrib` is kept as an alternative for gateways that cannot be patched.

## Why CSTP and not the IP packet

An IP packet has nowhere to put this: IPv4 options are stripped or ignored on
the way, and anything visible to the destination also tells every website you
talk to which app you used. The tunnel is the only hop that is both ours and
private, so the tag belongs in the CSTP framing, which is already per-packet.

ocserv's CSTP data packet header is 8 bytes and is validated strictly
(`src/worker-vpn.c:parse_cstp_data`):

    'S' 'T' 'F' 0x01 | len_hi len_lo | AC_PKT_DATA | 0x00

`len` counts the payload, and `buf_size` must be exactly `8 + len`. So the
metadata cannot be added *around* the header without breaking stock servers.
Instead it goes at the front of the payload, and the length keeps its meaning —
metadata plus packet.

## Negotiation

Client → server, in the CSTP `CONNECT` request:

    X-CSTP-Metadata: tlv1

Server → client, in the CONNECT response, only when it will strip the
container:

    X-CSTP-Metadata: tlv1

If the server does not answer with the header, the client sends plain packets
and nothing changes. This keeps stock ocserv working and makes the patch
invisible to clients that do not ask.

DTLS carries packets outside CSTP, so the client disables DTLS while metadata
is negotiated; otherwise those packets would arrive without attribution.

## Container

Payload of a CSTP data packet, when negotiated:

    offset 0   uint8   magic        0x4D ('M')
    offset 1   uint8   version      1
    offset 2   uint16  meta_len     total container length, big endian
    offset 4   ...     sub-TLVs     meta_len - 4 bytes
    offset meta_len    IP packet

Sub-TLV: `type:u8, length:u8, value[length]`. Receivers must skip unknown types,
which is what makes this extensible — a new attribute is a type number, not a
new protocol.

| type | name | value |
|------|------|-------|
| 1 | uid | uint32, network order; `0xffffffff` = unknown |
| 2 | protocol | uint8: 6 = TCP, 17 = UDP |
| 3 | sport | uint16, network order: client-side source port |
| 4 | appname | UTF-8 package name (reserved; not sent yet) |

Types 5..127 are unassigned. The container is identical to the EDNS0 option
65001 payload used on the `dns-edns-attrib` branch, so a receiver can share one
decoder for both carriers.

## What the server does with it

On each data packet, when negotiated: validate magic/version/`meta_len`, hand
the TLV block to whatever wants it (a log line at `LOG_INFO`, a metrics
counter, or a per-flow table join), then forward the IP packet starting at
`meta_len`. Nothing is added to packets travelling towards the client.
