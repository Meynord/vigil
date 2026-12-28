# Vigil network support

**Vigil — Not yet supported on Solana.** This limitation belongs to Meynord and does not reduce a project score. Each subject check reads at most 16 contract and wallet addresses in total. Historical wallet tracing is separate from balance observations and is currently limited to Robinhood Chain.

Compare the assessment capability register with the narrower Vigil reading paths. These are configured capabilities, not live connection tests. Market data may come from an external provider.

## All networks

| Network | Source checks | Vigil contract reads | Factory events | Holder scan |
| --- | --- | --- | --- | --- |
| Robinhood Chain | supported | Eligible | Eligible | Eligible |
| Ethereum | supported | Eligible | Eligible | — |
| BNB Chain | supported | Eligible | Eligible | — |
| Base | supported | Eligible | Eligible | — |
| Starknet | unsupported | — | — | — |
| Solana | unsupported | — | — | — |
| HyperEVM (Hyperliquid) | partial | Eligible | — | — |
| HyperCore (Hyperliquid L1) | unsupported | — | — | — |
| Elysium (Kinetiq) | partial | Eligible | — | — |
| Arbitrum One | supported | Eligible | — | — |
| Optimism | supported | Eligible | — | — |
| Polygon PoS | supported | Eligible | — | — |
| Avalanche C-Chain | supported | Eligible | — | — |
| Core \* | supported | Eligible | — | — |
| Citrea \* | supported | Eligible | — | — |

\* Internal project intake only. A dash means this reading path is unavailable.

Network support does not override report type. A trading app can have web monitoring without contract monitoring. Supported source checks still require matching source files.

[Meynord Vigil →](README.md) · [Audit methodology →](https://github.com/Meynord/audit-methodology)

[Back to Vigil](README.md)
