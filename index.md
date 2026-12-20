---
layout: home
---

I'm a software engineer in Lagos. I work mostly on backend and systems software, primarily in Rust, Go and Zig. Over the last few years I've worked at [Komodo](https://komodoplatform.com/en/docs/start-here/core-technology-discussions/komodo-defi-framework/), building DeFi wallets, atomic swaps and blockchain protocol integrations. I also built the backend for [Khoomi](/building-khoomi.html), a handmade marketplace, in Go.

I like reading about and understanding how hardware and software work at the lowest level. I also like improving the software I use, and have contributed to [rust-clippy](https://github.com/rust-lang/rust-clippy), [rustfmt](https://github.com/rust-lang/rustfmt), [REVM](https://github.com/bluealloy/revm), [Penumbra](https://github.com/penumbra-zone/penumbra), [Slint](https://github.com/slint-ui/slint), [azure-sdk-for-rust](https://github.com/Azure/azure-sdk-for-rust) and others. I sometimes stream the work on [Twitch](https://twitch.tv/borngraced) and [YouTube](https://www.youtube.com/@stackpointersp).

Lately I've been loving Zig, and I'm building a [RISC-V RV32I emulator in Zig](https://github.com/borngraced/rv32i-vm-zig) on stream.

## Things I've built

- [Khoomi](/building-khoomi.html), the Go backend for a handmade marketplace: multi-vendor orders, inventory, wallets and payouts.
- [librustzcash](https://github.com/GLEECBTC/librustzcash), where I ported Komodo's Zcash client to the browser through WASM by making its wallet backend async ([#8](https://github.com/GLEECBTC/librustzcash/pull/8)), and fixed how unconfirmed change notes count toward shielded balances ([#10](https://github.com/GLEECBTC/librustzcash/pull/10)).
- [DDW](https://www.dontdiewondering.com), a magazine platform built with Next.js and TypeScript, with memberships, gated content and CMS-backed publishing.
- [rv32i-vm-zig](https://github.com/borngraced/rv32i-vm-zig), a RISC-V emulator, built on stream.
- [packed_bits](https://github.com/borngraced/packed_bits), a `no_std`, const-friendly bit-packing library for Rust.
- [paged-small-vec](https://github.com/borngraced/paged-small-vec), an inode-style vector with inline storage and fixed-size heap chunks.
- [Ferese](https://github.com/ferese-wm/ferese), a Wayland desktop with its own compositor, shell, settings and lock screen.
- [WalletConnect Rust](https://github.com/GLEECBTC/WalletConnectRust), where I implemented the [Core Pairing API](https://github.com/GLEECBTC/WalletConnectRust/pull/3) and [WASM WebSocket support](https://github.com/GLEECBTC/WalletConnectRust/pull/1) for Komodo's integration.

[More projects and upstream work](/projects.html).
