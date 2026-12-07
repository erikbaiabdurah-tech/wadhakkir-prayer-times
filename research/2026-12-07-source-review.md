# Candidate source review — 2026-12-07

Research only. No source below has been approved for production integration by Wadhakkir.

## Mihrab Methods

Primary project evidence: [certification.json](https://github.com/MihrabHQ/mihrab-methods/blob/main/certification.json), [status](https://github.com/MihrabHQ/mihrab-methods/blob/main/docs/status.md), [methods](https://github.com/MihrabHQ/mihrab-methods/blob/main/docs/methods.md). This is a third-party reconstruction of official methods; its original comparison tables are not redistributed. Its certification is not our independent verification.

| Candidate | Places reported by project | Reported reference span | Assessment |
|---|---:|---|---|
| Kuwait | 46 areas | 2026–2027 | Standard Asr; one recurring reference table with regional offsets, not 46 independent tables. Verify current official app and offsets before approval. |
| UAE | 41 zones | 2026–2027 | Standard Asr; project reports a single reference year and no scheduled renewal. Check actual dates and official zones, especially Dubai. |
| Diyanet | 8,318 places | 2024–2027 | Standard Asr, high latitude and country-specific rules; some locations excluded and clocks differ. Verify local applicability and source permission. |
| Sweden | 108 local towns; 159 Diyanet places | 2026–2027 local; 2024–2027 Diyanet | Local reference exceptions documented; verify source discrepancies before approval. |
| Kazakhstan | 84 | 2025–2027 | Official Asr is Hanafi. Alternate standard Asr not validated. Blocked. |
| Qatar | 1 (Doha) | 2026-06-16 to 2026-12-31 | Standard Asr; incomplete years, revised calendar methodology, other regions not certified. Blocked. |
| UK Wifaqul Ulama | 81 | 2026–2027 | Certification covers Hanafi Asr; standard Asr printed but not certified. 2026 reference for only nine towns according to status notes. Blocked pending independent checks. |

## Mosque data services

- [MyLocalMasjid developer preview](https://www.mylocalmasjid.com/developers): API still in design according to its page; standard/Shafi methodology stated. Await access and full calendar coverage.
- [Masjidi](https://github.com/MasjidiApp/MasjidiAPI): documentation describes source/method and calculated/predicted indicators. Live API documentation could not be opened during this review. Need working sample, original timetable provenance and reuse terms.
- [Iqamah](https://iqamah.org/): mosque prayer/iqamah and calculation services. Live API documentation could not be opened during this review. Need distinguish source prayer-start times from calculated and congregation times.

Next gate: obtain original authority tables, confirm actual date/place coverage, standard Asr, local clock and source terms, compare independently with maximum deviation of two minutes per prayer. Do not treat provider self-certification or a successful API response as equivalent to approval.
