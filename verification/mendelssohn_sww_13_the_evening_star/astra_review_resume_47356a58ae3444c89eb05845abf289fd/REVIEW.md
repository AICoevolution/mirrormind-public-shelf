# The Evening Star — UNVERIFIED human-review delivery

The original independent Phase1–3 audit is preserved byte-for-byte. This continuation applied its corrections, restored the three continuous musical lines and missing marks, added two documented application errata, and validated the corrected primary. No human approval or publication is implied.

Primary: [UNVERIFIED_The_Evening_Star.musicxml](delivery_final/UNVERIFIED_The_Evening_Star.musicxml).

63 physical bars, 20 source systems, four pages. The final primary contains 1,195 pitched members. Independent playback matches 1,192 attacks after ties, including the explicit provisional grace realization. Production mapping covers all attacks; all 1,195 graphical pitched members match pitch, staff, voice, onset and duration. All 214 cross-staff beam groups match their exact members. Actual PROPER and engraving checks pass. The final XML-only encoding audit has no change requests; it does not establish complete encoding or Braille readiness.

CORE Apply is byte-identical; standalone CORE rebuild preserves sounding events and ties but is not a full engraving replacement. MARKS Apply preserves checked event and slur endpoints, fingerings, fermatas, ties, beams, dashes, pedals and wedges; its export limitations and normalization remain explicit. ROUTE is straight through bars 1–63.

## Unresolved human decisions and publication limitations

- **MUS-P015-SHARED** — P015, upper staff, q4, Bb4 melody/accompaniment. Does the shared Bb4 require both independent line memberships? Retained: Retain both frozen target memberships at q4 and the same printed pitch/duration; playback preserves both events.

- **MUS-GRACE-P031-P055** — P031/P055 opening upper grace and principal eighth. Confirm the unslashed grace reading and intended performance realization. Retained: Retain the frozen unslashed grace reading. Playback uses the documented consumer default of dividing the first eighth equally between grace and principal; this is provisional performance, not a printed timing claim.

- **FINGER-BRACKETS** — P025 accompaniment q4; P057/P059 accompaniment q1. Confirm shared-thumb bracket semantics and the exact chord-member anchoring of the printed 1. Retained: Retain digit 1 on the lower member of each implicated dyad. The print brackets are preserved in source images; their exact graphical bracket form is not reproduced in the primary.

- **VIEW-FINGER-SUBSTITUTIONS** — Printed substitutions throughout; examples P003 q0, P018 q3/q4.5, P048/P050 q3/q4.5. Review the small stacked substitution digits and restore the printed connecting arches or equivalent clear substitution layout before publication. Retained: Preserve technical/fingering substitution attributes and digit order; retain the current compact layout.

- **VIEW-SPARSE-RESTS** — P031/P055 accompaniment q0–3, lower staff. Remove the viewer-generated extra dotted-half rest from the unprinted accompaniment silence while retaining the printed bass rest. Retained: Primary silence carriers are print-object=no and do not sound. The renderer still shows a second rest in these sparse passages. Retain the verified primary and flag the display discrepancy.

- **VIEW-P031-PHRASE** — P031 opening grace through P032 opening, upper phrase continuation. Clarify the long phrase continuation so it reads as a slur rather than a straight tapering line. Retained: Retain the source-bound slur endpoints and current render; do not change the phrase reading to improve its shape.

- **VIEW-FOOTNOTE** — Opening performance note a), source page1 footnote. Restore the source footnote label and its full explanatory text in the publication layout. Retained: Store the full printed footnote verbatim in the primary miscellaneous field and REVIEW.md. It does not alter written 12/8 note values.

- **SEP-MARKS-LIMIT** — MARKS export: 308 fingerings and four direction-dashes elements; diagnostic normalization. Verify unsupported MARKS content in the primary before using a standalone layer rebuild or editing these symbols through SEP. Retained: Keep the primary as authoritative. Actual MARKS Apply retains all tested counts and exact note/slur endpoints, but export warns that fingerings and dashes are outside its vocabulary; slur numbers and child order normalize.

See [human_attention.json](human_attention.json) for bound source/render evidence and [human_attention_index.json](human_attention_index.json) for action and consequence grouping. Every human outcome remains null.

Printed footnote a): “The slight curtailing of the third note of each triplet should be maintained also where this note accompanies a melody note, so that the latter may always outlast the former.” This is performance guidance, not a written tuplet or authority to change 12/8 durations. The playback tempo of 80 quarter beats/minute is a consumer default, not a printed metronome reading.

No edition catalog was supplied in the released request; no edition precedent was inferred. The initial host-only resume validator failed because its archived host path is unavailable in the worker. The canonical staged-transport validator then passed all transported files and current authority; the host-only failure is retained as a diagnostic, not represented as changed evidence.
