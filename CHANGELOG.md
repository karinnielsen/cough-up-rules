# Changelog

Changes to `rules.json`. Newest first. Dates are when the rules were checked.

Every change moves `rules_version` forward, and its entry here names the new version.

## rules_version 2026-12-15

- Added `rules_version`, a date that bots compare between runs to see whether the rules changed.
- `schema_version` is now the whole number `1`, not the text `"1.0"`.
- Added `defaults`: when to chase a claim, when to warn about a deadline, and that sending without
  asking is off.
- Added `committed_reply_windows`: when a bot may rely on a carrier's reply time.
- No existing fact changed.

## 1.0 (15 December 2026)

First version.

- Regimes: UK261, EU261 (with the 2026/2202 reform from 23 October 2027), UK rail Delay Repay,
  EU rail 2021/782 with Eurostar, ferries (1177/2010, beta), coaches (181/2011, beta). The
  Montreal Convention and US DOT rules are included for reference, marked `out_of_scope_v1`.
- Flight claim windows for each UK nation and for 19 European countries (four of them still unknown).
- Values were checked against their sources on 14 and 15 December 2026. Each fact says whether it
  is `verified`, `secondary` or `unverified`.
