# `dhcp_wire` (`Blood-Libs/dhcp-wire`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dhcp-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dhcp-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dhcp-wire@v0.1.0 --name dhcp_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/dhcp-wire/](https://blood-libs.github.io/dhcp-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.058 ms | 0.190 ms | **Blood 3.26× faster** |
| WASM32 `Oz` gz | 6.3 KiB | 31.0 KiB | -80% |
| Native ELF / RSS | 152.2 KiB / 1872 KiB | 370.5 KiB / 2432 KiB | -59% ELF |
| LLVM Tests | 29/29 passed (1.53s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dhcproto` 0.15.0 + `critical-section` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`16669610714363292071`), ABBA interleaving, and `5×` liveness gates. Full harness and all 140 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 136-dhcp-wire Benchmark Workload (DHCPv4 RFC 2131/2132/3046 & DHCPv6 RFC 8415 Wire Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.058 ms/call | 0.190 ms/call | **Blood 3.26× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1872 KiB | 2432 KiB | -23% |
| **Native ELF binary** (stripped release) | 152.2 KiB | 370.5 KiB | -59% |
| **Release build time** (cold) | 1.8s | 11.5s | 6.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.064 ms/call | 0.389 ms/call | **Blood 6.09× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 17.8 KiB / **6.4 KiB** | 97.6 KiB / 31.5 KiB | -80% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 13.8 KiB / **6.3 KiB** | 84.9 KiB / 31.0 KiB | -80% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=29 executed=29 passed=29 failed=0 skipped=0 refused=0` (1.53s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.26× faster natively** (`0.058 ms` vs `0.190 ms`) and **Blood is 6.09× faster in WASM32** (-80% `Oz` gz), with `0 unsafe`, `caps: []`, -59% native ELF, and -23% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the MIT License (see [LICENSE](LICENSE)).
Independent clean-room implementation inspired by the IETF DHCP RFCs and informed by the
public wire design and test vectors of `bluecatengineering/dhcproto` (see [NOTICE.md](NOTICE.md)).
