# Read-only conflict observation

Linked to [repository-standards #192](https://github.com/edithatogo/repository-standards/issues/192).

- [x] Checked the active workflows, scripts and Conductor records on
  `b9a4946a`. The existing privacy check and native CI remain responsible
  for their own checks. No local conflict observer was found.
- [x] Validate the immutable shared caller with actionlint 1.17.1. The
  observer runs on completed CI, default branch pushes, manual requests
  and daily catch-up. It reads no triggering artifacts and cannot modify
  pull requests. Cache access stays off.
- [x] Local pytest with coverage passed 178 tests on each of Python 3.10.22
  and 3.11.18, with 96% coverage. Ruff lint and format and mypy passed on
  Python 3.15.3. Test-generated reports remain outside this change.
- [ ] Require normal protected integration and confirm the observer runs on
  the received default branch, a named CI completion and a scheduled event.
  There is no writer, merge, release or model authorization in this change.
