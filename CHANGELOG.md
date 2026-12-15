# Changelog

Changes to `rules.json`. Newest first. Dates are when the rules were checked.

Every change moves `rules_version` forward, and its entry here names the new version.

## rules_version 2026-12-17

Checked on 15 December 2026.

- Added `carriers`: for 40 airlines, train operators, ferry lines and coach operators, where to claim
  online. Each has `claims.web_form`, `claims.email` (a claims or complaints address, where one is
  published) and `claims.support_email` (the carrier's customer support email, a last-resort fallback).
  Every value has a `status`, a `source_url` and a note. `verified` means it was read on the carrier's
  own site; `none_found` means it wasn't on the official pages read, which doesn't prove none exists.
- No postal addresses are listed. Cough Up never sends a letter.
- 27 carriers have a support email; 13 have none on their official pages.
- No existing fact changed.

## rules_version 2026-12-16

Checked on 15 December 2026.

- Added when nothing is owed: extraordinary circumstances for UK and EU flights, and the exceptions
  and EUR 4 minimum for EU rail.
- Added that a flight arrives when a door opens, not when it lands.
- Added where to go next when a claim is refused: CEDR and the CAA for UK flights, enforcement bodies
  and courts for EU flights, and the Rail Ombudsman for UK rail.
- Added that Southern and Thameslink want the claim from the person who was delayed.
- Added `outer_limit`, the longest a claim might still work, for Italy, the Netherlands, Austria,
  Greece and Sweden. The figures were already in the notes.
- Added three rules to `defaults` for choosing between dates.
- UK flight dispute limits now cite the CAA. The figures haven't changed.
- The README no longer says bots carry a backup copy of the rules. They don't.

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
