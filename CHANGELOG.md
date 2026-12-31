# Changelog

All notable changes to `dhcp_wire` (`Blood-Libs/dhcp-wire`) are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-31

### Added
- **Shared wire primitives (`types.blood`, `error.blood`):**
  - `@derive(Copy, Eq, Show)` zero-allocation `DhcpError`, `ByteSpan`, `Ipv4Addr`, `Ipv4Net`,
    `Ipv6Addr`, `Ipv4ListIter`, `Ipv6ListIter`, and RFC 1035 DNS wire label codec
    (`DomainListIter`, `decode_domain_name_at` with compression pointer loop guard `MAX_DNS_JUMPS = 16`,
    `decode_domain_list`, `encode_domain_name_into`, `encode_domain_list_into`).
- **DHCPv4 codec (`v4.blood` — RFC 2131 / 2132 / 3046 / 3396 / 3442 / 3527 / 4702):**
  - Fixed 236-byte header + magic cookie `0x63825363` (`parse_header_v4`, `parse_header_v4_lenient`,
    `HeaderV4`, `Opcode`, `HType`, `FlagsV4`, `MessageTypeV4`).
  - Zero-allocation streaming iterators proven `@budget(max_heap_allocs: 0)`:
    `OptionIterV4`, `RawOptionV4`, `RelaySubOptIter`, `ClasslessRouteIter`, `ClientFqdnView`.
  - Owned `MessageV4` and 50+ typed `DhcpOptionV4` variants including Option 81 (`ClientFqdn`),
    Option 82 (`RelayAgentInformation` sub-options 1/2/4/5/6/10/11/unknown), Option 119
    (`DomainSearch`), Option 121 (`ClasslessStaticRoute` compact prefixes), RFC 3396 long-option
    splitting & concatenation, and RFC 2131 Option 52 (`OptionOverload`).
  - Encoders `encode_v4` and `encode_v4_into`.
- **DHCPv6 codec (`v6.blood` — RFC 8415 / 3646 / 3633):**
  - Fixed 4-byte client/server header (`parse_header_v6`, `HeaderV6`) and 34-byte relay header
    (`parse_relay_header_v6`, `RelayHeaderV6`) with `MessageTypeV6` and `StatusV6`.
  - Zero-allocation streaming views proven `@budget(max_heap_allocs: 0)`:
    `OptionIterV6`, `RawOptionV6`, `DuidView` (LLT/EN/LL/UUID/Unknown), `IaHeaderView`,
    `IaTaView`, `IaAddrView`, `IaPrefixView`, `StatusCodeView`, `OroIter`.
  - Owned `MessageV6`, `RelayMessageV6`, `PacketV6`, `Duid`, and typed `DhcpOptionV6` variants
    (`ClientId`, `ServerId`, `IaNa`, `IaTa`, `IaAddr`, `Oro`, `Preference`, `ElapsedTime`,
    nested `RelayMsg` bounded by `V6_MAX_DEPTH = 16`, `ServerUnicast`, `StatusCode`,
    `RapidCommit`, `InterfaceId`, `ReconfMsg`, `ReconfAccept`, `DnsServers`, `DomainList`,
    `IaPd`, `IaPrefix`, `InfoRefreshTime`, `SolMaxRt`, `InfMaxRt`, `Unknown`).
  - Single-pass length-backpatching encoders `encode_v6`, `encode_v6_into`, `encode_relay_v6_into`,
    `encode_packet_v6`, and `encode_packet_v6_into`.
- **Verification suite (29 tests):**
  - Upstream `dhcproto` canonical wire vectors, RFC compliance checks, error matrix,
    3 `@budget(max_heap_allocs: 0)` proofs, and 6 `std.Tape` round-trip & zero-trap fuzz tests.
