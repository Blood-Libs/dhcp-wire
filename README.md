# `dhcp_wire` (`Blood-Libs/dhcp-wire`)

Pure Blood (`v0.0.26`) binary wire codec for **DHCPv4** (RFC 2131 / 2132 / 3046 / 3396 / 3442 / 4702)
and **DHCPv6** (RFC 8415 / 3646 / 3633), featuring zero-allocation streaming option iterators and full
typed owned message encoders/decoders.

- **Pure library:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies (`std` only)
- **Universal targets:** native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports)
- **Zero-allocation fast path:** `parse_header_v4`, `OptionIterV4`, `RelaySubOptIter`, `ClasslessRouteIter`,
  `parse_header_v6`, `parse_relay_header_v6`, `OptionIterV6`, `DuidView`, `IaHeaderView`, `IaAddrView`,
  `IaPrefixView`, `StatusCodeView`, `OroIter`, `Ipv4ListIter`, `Ipv6ListIter`, and `DomainListIter` are
  all `@derive(Copy)` value types proven allocation-free via `@budget(max_heap_allocs: 0)`.

## Installation

Add `dhcp_wire` to your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "dhcp_wire"
            git: "https://github.com/Blood-Libs/dhcp-wire"
            tag: "v0.1.0"
            caps: []
        }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation DHCPv4 Streaming Decode

```blood
pub fn inspect_v4(pkt: [u8]) -> u32 fails { dhcp_wire.DhcpError } {
    let hdr: dhcp_wire.HeaderV4 = dhcp_wire.parse_header_v4(pkt)?
    let it: dhcp_wire.OptionIterV4 = dhcp_wire.OptionIterV4.from_packet(pkt)?
    let lease: u32 = 0u32
    loop {
        let .Some(opt) = it.next(pkt)? else { break }
        match opt.code {
            51u8 => lease = opt.as_u32(pkt)?,
            53u8 => { let _ = opt.as_message_type(pkt)? },
            82u8 => {
                let sit: dhcp_wire.RelaySubOptIter = opt.as_relay_iter()
                loop {
                    let .Some(sub) = sit.next(pkt)? else { break }
                    if sub.code == dhcp_wire.RELAY4_LINK_SELECTION {
                        let _ = sub.as_ipv4(pkt)?
                    }
                }
            },
            121u8 => {
                let rit: dhcp_wire.ClasslessRouteIter = opt.as_classless_routes_iter()
                loop {
                    let .Some(_) = rit.next(pkt)? else { break }
                }
            },
            _ => (),
        }
    }
    hdr.xid ^ lease
}
```

### Owned DHCPv4 & DHCPv6 Encode / Decode

```blood
pub fn roundtrip_v6() -> Vec<u8> fails { dhcp_wire.DhcpError } {
    let duid: Vec<u8> = dhcp_wire.Duid.Llt {
        hw_type: 1u16,
        time: 0x1C39_CF88u32,
        link_layer: [0x08u8, 0x00u8, 0x27u8, 0xFEu8, 0x8Fu8, 0x95u8],
    }.to_bytes()

    let msg: dhcp_wire.MessageV6 = dhcp_wire.MessageV6.new(.Solicit, [0x10u8, 0x08u8, 0x74u8])
    msg.opts = [
        .ClientId(move duid),
        .Oro([dhcp_wire.OPT6_DNS_SERVERS, dhcp_wire.OPT6_DOMAIN_LIST]),
        .ElapsedTime(0u16),
    ]
    let wire: Vec<u8> = dhcp_wire.encode_v6(msg)?
    let decoded: dhcp_wire.MessageV6 = dhcp_wire.decode_v6(wire.view_of())?
    assert decoded == msg
    wire
}
```

## Coverage & Parity vs `dhcproto`

| Area | Feature / RFC | `dhcp_wire` v0.1.0 | Notes |
|---|---|---|---|
| **DHCPv4 Header** | 236B BOOTP header + magic `0x63825363` (RFC 2131) | Full | Strict (`hlen <= 16`) & lenient parsers; zero-copy `chaddr`/`sname`/`file` views |
| **DHCPv4 Streaming** | Zero-alloc TLV iterator (`Pad=0`, `End=255`) | Full | `OptionIterV4` (`@derive(Copy)`, `@budget(max_heap_allocs: 0)`) |
| **DHCPv4 Options** | 50+ typed RFC 2132 options + `Unknown` | Full | SubnetMask, Router, DNS, Hostname, DomainName, Broadcast, NTP, RequestedIP, LeaseTime, Overload, MessageType, ServerId, PRL, Message, MaxMsgSize, T1/T2, ClassId, ClientId, RapidCommit, TZ, CaptivePortal, etc. |
| **DHCPv4 Relay (82)** | RFC 3046 / 3527 sub-options (1, 2, 4, 5, 6, 10, 11, Unknown) | Full | Streaming `RelaySubOptIter` + owned `Vec<RelaySubOption>` |
| **DHCPv4 Routes (121)** | RFC 3442 Classless Static Routes (compact prefixes) | Full | Streaming `ClasslessRouteIter` + owned `Vec<ClasslessRoute>` |
| **DHCPv4 FQDN & DNS** | RFC 4702 Option 81 + RFC 3397 Option 119 | Full | Supports both wire-encoded (`E=1`, RFC 1035 pointers) and ASCII (`E=0`) |
| **DHCPv4 Long Opts** | RFC 3396 option splitting & concatenation | Full | Auto-splits >255B on encode and reassembles on owned decode |
| **DHCPv4 Overload** | RFC 2131 Option 52 (`file` / `sname` option areas) | Full | Decodes overloaded `file` (bit 0) and `sname` (bit 1) |
| **DHCPv6 Header** | 4B client/server (`Solicit..Dhcpv4Response`) & 34B Relay | Full | `parse_header_v6`, `parse_relay_header_v6`, `PacketV6` |
| **DHCPv6 Streaming** | Zero-alloc 16-bit TLV iterator & nested IA views | Full | `OptionIterV6`, `DuidView`, `IaHeaderView`, `IaAddrView`, `IaPrefixView`, `OroIter`, `Ipv6ListIter`, `DomainListIter` (`@budget(max_heap_allocs: 0)`) |
| **DHCPv6 DUIDs** | RFC 8415 Section 11 (LLT=1, EN=2, LL=3, UUID=4, Unknown) | Full | Both zero-alloc `DuidView` and owned `Duid` |
| **DHCPv6 Options** | ClientId, ServerId, IANA, IATA, IAAddr, ORO, Preference, ElapsedTime, RelayMsg, ServerUnicast, StatusCode, RapidCommit, InterfaceId, ReconfMsg, ReconfAccept, DNSServers, DomainList, IAPD, IAPrefix, InfoRefreshTime, SolMaxRt, InfMaxRt, Unknown | Full | Nested `RelayMsg (9)` bounded by `V6_MAX_DEPTH = 16` |
| **Phase 2 / Omitted** | Bulk Leasequery (RFC 6926 opts 151-157), SIP Servers (120), Vendor-Identifying (125), DHCPv6 Auth (11) / NTP (56) / VendorOpts (17) | Raw `Unknown` | Preserved verbatim via `Unknown { code, data }` without data loss |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the MIT License (see [LICENSE](LICENSE)).
Independent clean-room implementation inspired by the IETF DHCP RFCs and informed by the
public wire design and test vectors of `bluecatengineering/dhcproto` (see [NOTICE.md](NOTICE.md)).
