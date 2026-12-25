# Dependency maintenance — 17 December 2026

The hosted Renovate App is the dependency proposal authority. This change adopts
the shared `github>edithatogo/renovate-config` preset and its read-only native
validator without changing model code or Python compatibility. The Auckland
Monday-before-06:00 window is expressed as `* 0-5 * * 1`; its timezone and window
are unchanged. Dashboard enablement is inherited from the shared preset instead
of duplicating its legacy boolean locally. The original PEP 621, requirements
and Actions managers remain enabled. The optional pre-commit manager enables
proposals for the three external hook repositories in `.pre-commit-config.yaml`. The bump
strategy and semantic commits remain unchanged.
The final wildcard package rule explicitly disables automerge, platform automerge
and additional dashboard approval for inherited dependency rules; all updates
including hook updates, still require existing repository CI and reviewed
integration. Inherited bounded
PR limits, security notifications and Actions grouping may change proposal
scheduling or grouping; validate effective hosted configuration separately.

[Repository-standards #2](https://github.com/edithatogo/repository-standards/issues/2)
owns estate-wide rollout. [Historical #190](https://github.com/edithatogo/nztaxmicrosim/pull/190)
removed Dependabot in the same commit as the local Renovate config. [Dashboard #194](https://github.com/edithatogo/nztaxmicrosim/issues/194)
and merged #195/#196 establish later hosted activity, not first-run-before-removal.
Do not reintroduce a competing version-update configuration.

The [Python 3.9 runner repair #198](https://github.com/edithatogo/nztaxmicrosim/pull/198)
is received at `360c903f90b0dc5e37ac4fa6914be4433bb58541`. Its receiving tree
exactly matches candidate `81665758566ecfa137bc226e6bdb9cfd6da43d04`, whose
three supported Python tests, lint, privacy and Codecov patch checks passed.
The Gemini review job failed before review because authentication was absent;
Codex/Copilot attempts also reported quota limits. Those operational failures
remain open and are not represented as successful reviews.

The current contribution instructions require automated linting and tests.
The inspected active ruleset requires resolved review conversations and zero
mandatory approvals. Ordinary protected integration still enforces all live
requirements. This refreshed configuration candidate must pass its own exact-head
native qualification after incorporating the received runner fix. Effective
hosted extraction requires a subsequent provider observation.

Unversioned Python requirements do not produce ordinary version-bump proposals.
This change does not introduce a lockfile or claim that those dependencies are
reproducibly locked. Subsequent coverage acceptance must record that boundary
explicitly. The shared privacy action and validator workflow references remain
immutable, with changes requiring their separate review.

No credential, permissions, review rule, check, expenditure, scientific or empirical
acceptance changes are included. This note is independent of in-flight
registry/Conductor PRs #185/#186.
