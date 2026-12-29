# Meynord Vigil

Meynord Vigil checks what has changed since a public assessment. Each observation belongs to a specific project, source and time. A signal opens a question for review. It cannot approve a finding, change a score or publish a revision.

**Monitoring guide**<br>These are documented defaults. This repository is not a live status page and cannot confirm that monitoring is running.

**Vigil — Not yet supported on Solana.** This limitation belongs to Meynord and does not reduce a project score. Each subject check reads at most 16 contract and wallet addresses in total. Historical wallet tracing is separate from balance observations and is currently limited to Robinhood Chain.

[Monitoring method](monitoring-methodology.md) · [Signals](alert-classification.md) · [Network support](network-support.md) · [Limits](monitoring-limitations.md)

## A service of its own

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

## Coverage by report type

| Publication | Eligible observations |
| --- | --- |
| Project | Website and documents, eligible contracts, token market data, identified token balances and holder observations where available. |
| Launchpad | Website and documents, supported platform contracts and eligible factory activity. A platform listing does not subscribe every launched token or provide a token balance feed. |
| Trading platform | The standalone trading publication currently forwards only the website. Documents, certificate and domain dates can be checked. Contracts, wallet balances, private orders and execution are outside that feed. |

The current standalone trading feed has no contract addresses. Check actual observations before claiming coverage.

## From publication to review

1.  Vigil is turned on for one project, by an order of its own. Publishing a report does not start it. It reads public project records and the published assessment. Private drafts, confidential reports and standalone token scans are excluded.
2.  Establish a baseline for each readable signal. A draft monitoring plan does not start monitoring.
3.  Compare the next valid reading to the last successful one. Preserve missing values as unknown.
4.  Record a qualifying change with its source and before-and-after values. Review the evidence before revising a conclusion.

## Worked examples

These examples use assumed values to show how a signal is read. They describe no actual project and no actual monitoring result.

| Signal | Before | After | Priority | Review |
| --- | --- | --- | --- | --- |
| Liquidity fell 18% · Pool liquidity · USD | $100,000 | $82,000 | High priority | Compare reserves in token units, the quote price and liquidity position events. A dollar decline alone does not prove funds were withdrawn. |
| Implementation changed · Proxy implementation | Revision A | Revision B | High priority | Confirm the upgrade event and review the new source. The prior assessment remains tied to revision A. |
| Launch activity paused · Factory events per 24 hours | 12 events | 0 events | Review | Confirm the observed block range and check whether the launch calendar explains the quiet window. |
| Source unavailable · Wallet share of supply | 6.1% | No response | Unknown | Preserve the last successful reading. Do not record zero, create a movement alert or infer that the balance is unchanged. |

## What Vigil monitors

Read each signal to see its prerequisites and how to interpret a change.

**Markets and pools**

**A named token and market pair**<br>Compare price, pool liquidity, 24-hour volume and listing availability. A lower dollar value can reflect price movement even if no position was withdrawn.

**Ownership and upgrades**

**A supported contract and successful chain read**<br>Compare owner, implementation, deployed code, pause status, timelock delay and fees where readable. A changed implementation requires a fresh look at the code behind the same address.

**Identified wallets**

**A token and published wallet addresses**<br>Compare balances as shares of supply. A move of one percentage point warrants review and five points raises priority. Trace the destination before attributing intent.

**Holders and liquidity positions**

**An eligible Robinhood Chain token during a deep check**<br>Compare holder count, top-ten concentration, liquidity positions and unlock dates. A holder drop of 5% or a top-ten increase of one percentage point warrants attention.

**Launch activity**

**A launchpad with a published factory on a supported network**<br>Compare observed factory events in adjacent 24-hour windows. Activity followed by silence prompts review. A quiet period alone does not prove a launchpad has stopped operating.

**Website availability**

**A published website**<br>Check reachability and available security contact information. Confirm interruptions independently before describing a service outage.

**Documentation and audit links**

**Public pages and linked documents**<br>Compare available text and references. Check whether a revised statement changes the scope of an earlier finding or points to another contract version.

**Certificate dates**

**A website with readable TLS details**<br>During deeper checks, track certificate expiry and renewal. An approaching expiry is a maintenance reminder, not evidence that a site is compromised.

**Domain registration**

**A public registration expiry record**<br>Review expiry dates and subsequent changes when data is available. Missing registration data leaves the date unknown.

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
