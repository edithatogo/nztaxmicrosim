# Dependency maintenance — 7 December 2026

The hosted Renovate App is the dependency proposal authority. This change adopts
the shared `github>edithatogo/renovate-config` preset and its read-only native
validator without changing model code or Python compatibility. Preserve the local
Auckland weekly schedule, enabled managers, bump strategy and semantic commits.
The final wildcard package rule explicitly disables automerge, platform automerge
and additional dashboard approval for inherited dependency rules; all updates
still require existing repository CI and reviewed integration. Inherited bounded
PR limits, security notifications and Actions grouping may change proposal
scheduling or grouping; validate effective hosted configuration separately.

[Repository-standards #2](https://github.com/edithatogo/repository-standards/issues/2)
owns estate-wide rollout. [Historical #190](https://github.com/edithatogo/nztaxmicrosim/pull/190)
removed Dependabot in the same commit as the local Renovate config. [Dashboard #194](https://github.com/edithatogo/nztaxmicrosim/issues/194)
and merged #195/#196 establish later hosted activity, not first-run-before-removal.
Do not reintroduce a competing version-update configuration.

The existing [Python 3.9 runner repair #198](https://github.com/edithatogo/nztaxmicrosim/pull/198)
has successful three-version tests, lint, privacy and Codecov patch but the
Gemini review job fails without an authentication method. Preserve all current
checks and supported Python versions; qualify the runner fix and actual receiving
coverage, then this candidate's native and hosted effective preset validation.
No credential change or security/review gate bypass. No publication or empirical
acceptance. This note is independent of in-flight registry/Conductor PRs #185/#186.
