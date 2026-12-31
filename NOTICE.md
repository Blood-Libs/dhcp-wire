# NOTICE

`dhcp_wire` (`Blood-Libs/dhcp-wire`) is an independent, clean-room pure Blood
implementation of the DHCPv4 and DHCPv6 wire protocols.

## Upstream Reference Studied

- **Project:** `dhcproto` (`bluecatengineering/dhcproto`)
- **Repository:** <https://github.com/bluecatengineering/dhcproto>
- **Commit SHA studied:** `61945614344ba5625d5e04eee00e5c2a6c48d828` (2026-12-31)
- **Rust crate benchmarked:** `dhcproto` `0.15.0` (crates.io)
- **Original Copyright:** Copyright (c) 2021 Bluecat (Evan Cameron, Ian Laidlaw, and contributors)
- **Original License:** MIT License

## Standards & Specifications Implemented

- **RFC 2131:** Dynamic Host Configuration Protocol (DHCPv4)
- **RFC 2132:** DHCP Options and BOOTP Vendor Extensions
- **RFC 3046:** DHCP Relay Agent Information Option (Option 82)
- **RFC 3396:** Encoding Long Options in DHCPv4
- **RFC 3442:** The Classless Static Route Option for DHCPv4 (Option 121)
- **RFC 3527:** Link Selection Sub-Option for DHCP Relay Agent Information (Option 82 sub-option 5)
- **RFC 3646:** DNS Configuration Options for DHCPv6 (Options 23, 24)
- **RFC 4702:** The DHCP Client FQDN Option (Option 81)
- **RFC 8415:** Dynamic Host Configuration Protocol for IPv6 (DHCPv6, obsoleting RFC 3315 & RFC 3633)
- **RFC 1035:** Domain Names — Implementation and Specification (wire label encoding)

This repository contains no code copied verbatim from `dhcproto`; all Blood
source files are original implementations written to conform byte-for-byte with
the IETF RFC wire specifications and are licensed under the MIT License
(see `LICENSE`).
