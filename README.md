# Hi, I'm Naezo

Rust engineer working on Solana infrastructure: transaction sending, RPC, networking.

### Open source
- **Agave** [#17033](https://github.com/anza-xyz/agave/pull/17033): `tpu-client-next` now waits for its worker tasks on shutdown instead of dropping them.
- **rustc** [#166346](https://github.com/rust-lang/rust/pull/166346): fixed a compiler crash when a pattern contains an invalid constant.
- In progress: [better leader tracking](https://github.com/anza-xyz/agave/issues/17111) in `tpu-client-next`(window-end estimation and RTT-based leader skipping).

### Projects
- [solana-tx-scheduler](https://github.com/0xNaezo/solana-tx-scheduler): do validators order transactions by fee or by arrival? 4,858 mainnet transactions, 25 validators, open data.
- [CascadeRPC](https://github.com/0xNaezo/CascadeRPC): lock-free, zero-copy Rust JSON-RPC reverse proxy with spillover failover and CU-aware rate limiting.

### Contact
Open to Rust and Solana infrastructure work: [Telegram](https://t.me/x0Naezo).
Automation and web projects: [nightloom-dev](https://github.com/nightloom-dev).
