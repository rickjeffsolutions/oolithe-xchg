# CHANGELOG

All notable changes to OolitheXchg are noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-05-30

- Hotfix for quota allocation rounding errors on partial-lot auctions — Crown Estate tonnage figures were truncating below 500m³ lots in some edge cases (#1337)
- Fixed an issue where the EIS auto-generator was pulling the wrong baseline sediment data for ICES rectangle lookups west of 4°W
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Rewrote the Habitats Directive screening workflow to handle the new 2024 competent authority checklist format — the old template was rejecting valid Appropriate Assessment outputs from MMO submissions (#892)
- Added bulk CSV import for licensed deposit coordinates so operators don't have to click through the map interface one polygon at a time
- Matching engine now weights buyer bids against remaining annual extraction headroom, not just per-lot volume; this was causing some weird behavior in multi-tranche listings
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched a session persistence bug that was logging users out mid-auction if the lot countdown timer hit zero during a slow DB write (#441)
- The PDF export for environmental statements now correctly embeds the annex tables — previously they were rendering as blank pages on anything generated through the batch queue
- Minor fixes

---

## [2.2.0] - 2025-08-19

- Initial implementation of the UK/EU dual-licensing view; operators working across both jurisdictions can now manage Crown Estate consents and OSPAR obligations from one dashboard without switching contexts
- Added deposit classification tags (marine sand, coarse aggregate, shell fraction) to listing cards and wired them into the search filters — should have done this ages ago honestly
- Overhauled the notification system for bid status changes; the old one was firing duplicate emails on matched lots and several operators complained
- Performance improvements