# Baby Bank Ops Console

This repository is a peer system component for the Baby Bank demo.

It documents operational assumptions for the deployed Baby Bank contracts, but
it is not a dependency of `baby_bank_foundry_no_toml`. The two repositories are
linked only as related context.

## Relationship

- `baby_bank_foundry_no_toml`: Solidity contracts.
- `baby_bank_ops_console`: off-chain operational context and runbooks.

The contracts can be built, reviewed, and deployed without this repository.
This repository helps reviewers understand user flows, operator expectations,
and incident response procedures around those contracts.

## Useful Context

- Operators track registered account names by their hash.
- Deposits are initiated for an intended recipient.
- Withdrawals are monitored for unexpected payouts.
- Alerts focus on suspicious payout spikes and repeated failed deposits.

