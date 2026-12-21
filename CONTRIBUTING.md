# Contributing

Work in `feature/**`, `fix/**` or `dev/**`. Open a pull request to the intended `release/**` branch; promote releases to `main` via pull request. During initial bootstrap, maintainers prepare release branches from the exact reviewed main revision. Do not push directly to protected branches or bypass checks. Keep changes focused, include tests and document compatibility and rollback implications. Never include credentials, private identifiers or raw deployment evidence. Changes within a major version must remain backward compatible.

## Merge review

Use release/X.Y.Z as the integration branch. Require the current synthetic merge commit to have the reviewed base and head as its parents. Check flowaxis-merge, resolve review conversations and rerun checks after any base or head change. A draft or stale candidate is ineligible. A green job does not grant permission to merge, publish or change branch or tag protections. Keep stable releases immutable and reserve major aliases for compatible releases after qualification.
