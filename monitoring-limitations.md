# Monitoring limitations

[Back to Vigil](README.md)

## A service of its own

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

**Vigil — Not yet supported on Solana.** This limitation belongs to Meynord and does not reduce a project score. Each subject check reads at most 16 contract and wallet addresses in total. Historical wallet tracing is separate from balance observations and is currently limited to Robinhood Chain.

## Schedule and network coverage

Routine checks default to every 6 hours. Deeper checks default to every 24 hours and include holder data, certificate and domain dates. Actual intervals can change. A missed check is a gap in coverage.

**Launch activity and contract reads**

Robinhood Chain, Ethereum, BNB Chain and Base. Factory activity requires an identified factory. Only Robinhood Chain currently supports the holder and liquidity position scan.

**Other supported contract and wallet reads**

HyperEVM, Elysium, Arbitrum One, Optimism, Polygon, Avalanche C-Chain, Core and Citrea. No holder scan or factory event count here.

**Solana, Starknet and HyperCore**

No on-chain Vigil coverage in the current configuration. Separate assessment capabilities do not establish monitoring.

## When a signal appears

Price movements of at least 10% are recorded, with higher attention from 20%. Liquidity changes of at least 10% are recorded, with declines prioritized. A volume spike requires at least five times the previous value and at least $10,000 in 24-hour volume.

Trading app monitoring covers public web material only. Private balances, execution and withdrawal success remain outside this feed. For launchpads, activity counts do not establish token quality.

## Reading coverage

**Observed** means a source answered at the recorded time. **Unavailable** means a reading failed. **Uncovered** means the network or required address is unsupported or missing. **Not applicable** means the subject lacks the relevant feature.

[How scores are calculated →](https://github.com/Meynord/audit-methodology/blob/main/scoring-methodology.md)

## Timing and interpretation

A factory event can reflect activity other than a new token. The first reading sets a starting block. The next reading covers at most 500,000 blocks. Data outside that range may be missed. Pool quotes from a market provider are distinct from direct position reads.

[Network coverage →](https://github.com/Meynord/audit-methodology/blob/main/network-coverage.md) · [Evidence framework →](https://github.com/Meynord/audit-methodology/blob/main/evidence-framework.md) · [Scoring methodology →](https://github.com/Meynord/audit-methodology/blob/main/scoring-methodology.md)
