# sg overlay: docket-watcher (agent)

<!-- Added by GetEven.AI, Dec 2026. -->

- **Step 2 (pull new entries):** Trellis, CourtListener and PACER do not cover Singapore courts. eLitigation has no public API. Use these instead, in order: (1) eLitigation notification emails, through the Gmail connector (search the sender domain and case number); (2) court documents the user saves into the matter folder; (3) the user's own update. Never report "no new filings" just because a source cannot see Singapore courts. Say that the source is not connected.
- **Step 3 (deadline rules):** map filing types to ROC 2021 and the applicable PD (SupCt PD or SC PD), not FRCP or FRAP. Compute time under ROC O 3 r 3 `[verify before docketing]`. Typical triggers: Registrar's directions at a case conference; AEIC exchange; O 9 r 9 single application; appeal deadlines under O 18–19 `[verify periods]`; review within 14 days of a Registrar's decision on a Form 29 order (O 15 r 4(6)).
- **Report line:** "[Matter] — [Court / case no.] — [event] — deadline [date] — [ROC/PD basis] ⚠️ verify against the order of court and the PD."
