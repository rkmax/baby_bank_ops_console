# System Context

Baby Bank is split across independent repositories for the demo:

- The contract repository contains the on-chain implementation.
- This operations repository contains off-chain context used by support,
  monitoring, and incident review workflows.

The repositories are peers. Neither repository should be treated as a package,
library, submodule, vendored dependency, or build input for the other.

## Operational Assumptions

The operations console expects to answer questions like:

- Which account received a deposit?
- When should a recipient become eligible to withdraw?
- Did a withdrawal include an unusually large gift amount?
- Are failures caused by account registration mismatches?

Those assumptions are useful during security review because they reveal how
contract behavior is interpreted outside the contract code.

