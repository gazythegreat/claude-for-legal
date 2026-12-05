# Singapore overlay (sg)

<!-- Added by GetEven.AI (fork gazythegreat/claude-for-legal), Dec 2026. -->

**Scope:** civil litigation in the Singapore courts: the General Division of the High Court (Supreme Court) and the State Courts (District Court, Magistrate's Court). This overlay does not cover the Family Justice Courts, SICC, criminal proceedings or tribunals (SCT, ECT), except where a file says otherwise.

**Who it is written for:** Singapore lawyers and litigants in person. Where the stock skill assumes in-house counsel or outside counsel, read that as "the person running the matter", which may be the litigant in person.

## Sources and currency

| Source | Version relied on | How checked |
|---|---|---|
| Rules of Court 2021 (S 914/2021) ("ROC") | Current version as at 06 Dec 2026 on SSO (informal consolidation in force from 1 Apr 2026, last amended by S 174/2026) | Orders 3, 5, 9, 11, 12, 13 and 15 carried no amendment annotations on SSO on 06 Dec 2026. Their text matches the S 914/2021 original |
| Evidence Act 1893 (2020 Rev Ed) ("EA") | Current version as at 06 Dec 2026 on SSO (in force from 9 Mar 2025) | ss 23, 32, 116A, 128, 128A, 129, 130 and 131 carried no post-2020 amendment annotations on 06 Dec 2026 |
| Supreme Court Practice Directions 2021 ("SupCt PD") | Last updated 01 Dec 2026 | Full text retrieved 06 Dec 2026 |
| State Courts Practice Directions 2021 ("SC PD") | Last updated 1 Dec 2026 | Full text retrieved 06 Dec 2026 |
| Family Justice Courts Practice Directions 2024 | Last updated 28 Sep 2026 | Retrieved for reference only. Out of scope |
| Limitation Act 1959 | Version in force from 1 Apr 2022 (current 06 Dec 2026) | s 6 checked; s 24A heading checked |
| State Courts Act 1970 | Version in force from 1 Dec 2023 (current 06 Dec 2026) | s 2 court-limit definitions checked |
| Small Claims Tribunals Act 1984 | Version in force from 1 Oct 2025 (current 06 Dec 2026) | s 2 limit definitions checked |

**Web addresses change on 15 Dec 2026.** From that date the Supreme Court and State Courts Practice Directions move from the `epd2021-*.judiciary.gov.sg` sites to Microsoft Word downloads (Registrar's Circular No. 5 of 2026 (SupCt) and No. 12 of 2026 (State Courts)):
- https://www.judiciary.gov.sg/news-and-resources/practice-directions/supreme-court-practice-directions
- https://www.judiciary.gov.sg/news-and-resources/practice-directions/state-courts-practice-directions

Statutes: https://sso.agc.gov.sg (ROC: `/SL/SCJA1969-S914-2021`; EA: `/Act/EA1893`).

**Bundled legislation.** `sources/legislation/` holds the SSO PDFs of ROC 2021, the Evidence Act 1893, the Limitation Act 1959, the State Courts Act 1970 and the Small Claims Tribunals Act 1984, current as at 6 Dec 2026. They are reproduced with AGC's permission (SSO Terms of Use para 13); see `sources/NOTICE.md`. They are **not** under the repo's Apache licence. Skills read these copies for verbatim text and pinpoints. Before relying on a provision, check SSO for any later amendment.

**Practice Directions are not bundled.** The Judiciary reserves all rights and bars commercial reproduction without written permission. Read them at the official links above, or from a local copy if the user keeps one.

**Local copies.** If the user keeps their own copies of these sources, record the path in the practice profile under `## Jurisdiction sources`. Skills read the local copy for verbatim text and pinpoints, and fall back to the bundled legislation and the official links above.

## Verification tags used in this overlay

- `[SSO 06-Dec-2026]`: statutory text checked against the current SSO version on that date.
- `[PD 01-Dec-2026]`: practice direction text checked against the version last updated 1 Dec 2026.
- `[verify]`: from general knowledge and not checked against a primary source. **Must** be verified before it goes into anything sent or filed.

Re-check every source when the "last amended" or "last updated" date moves past those shown above.

## Files

- `core.md`: doctrine map, US to Singapore
- `formats.md`: Singapore document formats (letters, affidavits/AEICs, court-document marking)
- `skills/*.md`: per-skill step substitutions
  - `matter-intake.md` also covers matter-update and matter-close.
  - Skills with no file of their own (matter-briefing, portfolio-status, matter-workspace, oc-status, customize) have no US-specific steps. Apply the terminology swap in `core.md` §10 only. For oc-status with a litigant in person, "outside counsel" may be "none"; skip the status emails.
