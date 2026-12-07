# Mihrab Methods: full catalogue eligibility audit — 2026-12-07

All 21 methods in the upstream certification record were screened against Wadhakkir requirements: original recognized source, complete 2026 and 2027, standard Asr, Fajr/Isha and sunrise coverage, local time and geography, and independently compared absolute deviations no greater than two minutes. This is a catalogue/documentation audit, not a full comparison of every timetable value. No candidate is newly approved for production.

Upstream certification blob: `0806046a3616a8692fa78870a7bf6850c657434f`. Original reference tables are not distributed by Mihrab; its self-reported verification cannot replace our independent checks. See [certification](https://github.com/MihrabHQ/mihrab-methods/blob/main/certification.json), [status notes](https://github.com/MihrabHQ/mihrab-methods/blob/main/docs/status.md) and [methods](https://github.com/MihrabHQ/mihrab-methods/blob/main/docs/methods.md).

| Method | Reported places | Reported check span | Blocking issue | Wadhakkir status |
|---|---:|---|---|---|
| sweden | 108 | 2026-01-01 – 2027-12-31; 2024-01-01 – 2027-12-31 | Standard Asr; published local table has 854 excluded times and Kiruna excluded. Original full-year tables not independently retrieved. | NOT VERIFIED |
| diyanet | 8318 | 2024-01-01 – 2027-12-31 | Standard Asr; full reported span, excluded places and special clock rules. Original API requires access; official full annual tables not independently retrieved. | NOT VERIFIED |
| morocco | 164 | 2026-08-27 – 2026-12-31 | Only Aug–Dec 2026. | NOT VERIFIED |
| algeria | 68 | 2026-10-01 – 2027-06-05 | Only Oct 2026–Jun 2027; check signed noon-shadow rule in southern locations. | NOT VERIFIED |
| indonesia | 517 | 2026-10-07 – 2027-01-31 | Only Oct 2026–Jan 2027. | NOT VERIFIED |
| turkiyetakvimi | 821 | 2025-12-31 – 2027-01-02 | 2027 almost entirely absent. | NOT VERIFIED |
| kazakhstan | 84 | 2025-01-01 – 2027-12-31 | Hanafi Asr only. | NOT VERIFIED |
| egypt | 77 | 2026-01-01 – 2026-12-31 | 2027 absent. | NOT VERIFIED |
| brunei | 4 | 2025-01-09 – 2026-12-31 | 2027 absent; some source errors excluded. | NOT VERIFIED |
| qatar | 1 | 2026-06-16 – 2026-12-31 | Only Jun–Dec 2026; Doha only. | NOT VERIFIED |
| kuwait | 46 | 2026-01-01 – 2027-12-31 | Standard Asr; recurring undated reference table, 46 encoded offsets; original table not independently verified. | NOT VERIFIED |
| jordan | 17 | 2026-01-01 – 2026-12-31 | 2027 absent. | NOT VERIFIED |
| tatarstan | 44 | 2026-01-01 – 2026-12-31 | Hanafi Asr; 2027 absent. | NOT VERIFIED |
| cdum | 18 | 2026-01-01 – 2026-12-31 | Hanafi Asr; 2027 absent. | NOT VERIFIED |
| albania | 22 | 2026-01-01 – 2026-12-31 | 2027 absent. | NOT VERIFIED |
| bulgaria | 48 | 2026-01-01 – 2026-12-31 | 2027 absent. | NOT VERIFIED |
| banuri | 100 | 2026-01-01 – 2026-12-31 | Hanafi Asr; 2027 absent. | NOT VERIFIED |
| uae | 41 | 2026-01-01 – 2027-12-31 | Standard Asr; reference described as one year despite 2026–27 certification range; full original years and zone mappings not independently verified. | NOT VERIFIED |
| tehran | 31 | 2025-03-21 – 2027-03-20 | Asr and Isha are not certified; coverage ends March 2027. | NOT VERIFIED |
| wifaq | 81 | 2026-01-01 – 2027-12-31 | Certified Hanafi Asr, not standard Asr; 2026 original reference for only nine towns per notes. | NOT VERIFIED |
| tunisia | 26 | 2025-01-01 – 2027-01-07 | 2027 mostly absent; sunrise not certified. | NOT VERIFIED |

## Priority candidates

1. Kuwait: original authority table and offsets requested; preliminary external comparison only, see issue #4.
2. UAE: obtain official annual zone tables from Awqaf/IACAD; verify 2027 coverage and each zone.
3. Diyanet: [official API](https://awqatsalah.diyanet.gov.tr/) exists; direct full tables not retrievable in this review. Obtain authorized access and verify geography and local applicability before use.
4. Sweden: [Islamiska Förbundet timetable](https://www.islamiskaforbundet.se/bonetider/) exists; retrieved view did not expose selected city/month or full year. Need explicit dated, city-specific rows for independent comparison.

Remaining 17 methods have known span or prayer-method blockers (some have both). No production database or application changes made.
