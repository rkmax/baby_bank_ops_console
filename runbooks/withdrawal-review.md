# Withdrawal Review

Use this runbook when monitoring withdrawals from the Baby Bank contracts.

## Signals

- Recipient balance before withdrawal.
- Configured withdrawal block.
- Actual block used for withdrawal.
- Gift amount, if any.
- Contract balance before and after payout.

## Review Questions

- Did the withdrawal happen after the configured block?
- Was the gift amount expected for the contract balance?
- Did the payout exceed the recipient balance by an unusual margin?
- Was the recipient registered before the deposit was created?

## Linked Contract Context

The withdrawal flow is implemented in
`../baby_bank_foundry_no_toml/contracts/baby_bank.sol`.

