# Changelog

Rule changes made after the test starts go here, with the date and the reason.

- 2026-11-24: Rules and code written. Test starts with the first rebalance on
  2026-11-30. No changes yet.

## 2026-11-30
- Initial buy ran at 14:51 ET instead of 10:00 ET. The 10:00 scheduled run
  stopped because demon/ had not been merged to main yet. The branch was
  merged and `demon.py rebalance` was run by hand the same day, inside the
  rules' timing window. No rule or code changes.
