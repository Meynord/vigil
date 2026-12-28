# Signal interpretation

[Back to Vigil](README.md)

**Vigil — Not yet supported on Solana.** This limitation belongs to Meynord and does not reduce a project score. Each subject check reads at most 16 contract and wallet addresses in total. Historical wallet tracing is separate from balance observations and is currently limited to Robinhood Chain.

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
