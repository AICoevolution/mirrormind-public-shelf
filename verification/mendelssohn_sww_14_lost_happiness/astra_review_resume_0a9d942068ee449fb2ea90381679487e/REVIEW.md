# Lost Happiness — UNVERIFIED human-review delivery

All 71 bars and 12 source systems have a completed independent phased audit. The authoritative score is [UNVERIFIED_Lost_Happiness.musicxml](delivery_final/UNVERIFIED_Lost_Happiness.musicxml). It is ready for human review, not publication. No human outcome or approval has been supplied.

The corrected score uses four continuous musical lines and restores source-supported notes, rests, beams, slurs, ties, fingerings, directions, clefs and the first/second-ending route. Exact before/after XML is in corrections_applied.json. Phase 1–2 and historical partial Phase 3 bytes remain unchanged; the complete Phase 3 specification supplements them.

Primary PROPER and engraving checks pass. Independent playback matches all 1,212 scheduled notes at the actual millisecond output precision; production checks verify all 1,368 displayed note/rest members and cursor mapping in two layouts. CORE rebuild and actual Apply preserve the musical projection; actual CORE Apply is byte-exact. Encoding schema/bounded semantic audit reports no change requests, with its stated coverage limitations.

MARKS projection remains LIMITED: it cannot express 321 fingering elements or three voice-bound hand-change texts. The full XML payload is preserved. The initial generic recheck incorrectly required a literal Slur token; the real token is (, as documented in the supplemental projection review. Raw reports remain intact.

Local rests, words and fingering display issues remain publication blockers. The score as a whole is readable and usable for comparison with the print. No repeated engineering repair or claim of perfect engraving is made. The default playback base is 80 BPM; the print specifies Allegro non troppo, not a metronome number.

No edition catalog was supplied for this job. Printed composer, arranger, lyricist and instrument labels are absent; namecard fields remain empty. Copyright text is preserved without inferring permission.

## Questions requiring human verification

- **cf8bdf15ff87 — P005**: Crowded middle D4 member in lower second-beat chord is uncertain; retain provisionally at q5/4 and q7/4 with Cb4/F4 for final human verification. Retained: Crowded middle D4 member in lower second-beat chord is uncertain; retain provisionally at q5/4 and q7/4 with Cb4/F4 for final human verification. Evidence: [reviewer/system_01.png](reviewer/system_01.png), [reviewer/P005_chord.png](reviewer/P005_chord.png)

- **b105cf2bb583 — P029**: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Retained: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Evidence: [reviewer/system_05.png](reviewer/system_05.png)

- **6514b201d0a9 — P029**: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Retained: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Evidence: [reviewer/system_05.png](reviewer/system_05.png)

- **3c44ca8a35f9 — P029**: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Retained: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Evidence: [reviewer/system_05.png](reviewer/system_05.png)

- **f5e3f8d13b37 — P029**: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Retained: The crowded lower second-beat D4 member is provisional, analogous to P005; preserve the Cb4/F4 chord and possible D4 for human inspection. Evidence: [reviewer/system_05.png](reviewer/system_05.png)

- **01c16394882d — P059**: Final printed upper C5 is present, but the rapid-group beam/rhythm ambiguity prevents a certain assignment to queried onset 7/4. Retain the existing provisional rapid-group interpretation; human must confirm the metrical duration and final attack. No additional C5 is authorized by this reader claim. Retained: Final printed upper C5 is present, but the rapid-group beam/rhythm ambiguity prevents a certain assignment to queried onset 7/4. Retain the existing provisional rapid-group interpretation; human must confirm the metrical duration and final attack. No additional C5 is authorized by this reader claim. Evidence: [reviewer/system_10.png](reviewer/system_10.png), [reviewer/phase2_audit_p59_answers_v1.json](reviewer/phase2_audit_p59_answers_v1.json)

- **943d4e37b4c5 — P059**: Final printed upper C5 is present, but the rapid-group beam/rhythm ambiguity prevents a certain assignment to queried onset 15/8. Retain the existing provisional rapid-group interpretation; human must confirm the metrical duration and final attack. No additional C5 is authorized by this reader claim. Retained: Final printed upper C5 is present, but the rapid-group beam/rhythm ambiguity prevents a certain assignment to queried onset 15/8. Retain the existing provisional rapid-group interpretation; human must confirm the metrical duration and final attack. No additional C5 is authorized by this reader claim. Evidence: [reviewer/system_10.png](reviewer/system_10.png), [reviewer/phase2_audit_p59_answers_v1.json](reviewer/phase2_audit_p59_answers_v1.json)

- **PHRASE-042 — P040–P044**: Confirm continuous upper phrase and whether P042–43 Db2 curve is a tie or slur. Retained: Retain continuous melody slur P040 q3/2–P044 q1 and bass slur P042 q0–P043 q0; bass reattack is provisional. Evidence: [reviewer/system_07.png](reviewer/system_07.png)

- **RHYTHM-055-059 — P055/P059**: Confirm rapid group durations and rhythmic beam numerals; does P059 bass sustain or repeat at q1? Retained: Retain eight melody sixteenths per bar and P059 single bass quarter followed by unprinted silence, as frozen inherited provisional reading. Evidence: [reviewer/system_10.png](reviewer/system_10.png)

- **PHRASE-056 — P056–P059**: Confirm short P056 curve ownership and long upper/lower phrase endpoints. Retained: Short melody slur P056 q0–q1 below; long upper P056 q3/2–P059 q7/4 above; bass P056 q1–P059 q0 below, all provisional. Evidence: [reviewer/system_10.png](reviewer/system_10.png)

- **PHRASE-060 — P060–P061**: Confirm upper phrase begins at initial C5 and lower curve indicates substitution rather than musical slur. Retained: Upper slur P060 q0–P061 q0; lower initial G3 fingering 5 to 1 substitution, no separate lower slur. Evidence: [reviewer/system_11.png](reviewer/system_11.png)

- **FINGER-SUB — P010/P017/P018/P035/P037/P040/P041/P058/P060**: Confirm substitution typography and order of paired finger digits. Retained: Retain ordered digit pairs as substitutions on the exact bound note; do not add new attacks. Evidence: [reviewer/phase3_notation_final_v1.json](reviewer/phase3_notation_final_v1.json)

- **FINGER-MEMBERS — P007/P054/P058**: Confirm crowded chord-member fingering assignments. Retained: Retain highest/lowest member attachments in final notation specification provisionally. Evidence: [reviewer/phase3_notation_final_v1.json](reviewer/phase3_notation_final_v1.json)

- **FINGER-UNCONFIRMED — P031/P036/P048**: Are the draft-only P031 bass 5, P036 final 2 and P048 melody 4 actually printed? Retained: Do not add these unconfirmed digits; source pixels and prior shorthand are both retained. Evidence: [reviewer/phase3_fingering_attachments_s4_s7_v1.json](reviewer/phase3_fingering_attachments_s4_s7_v1.json)

- **CHORD-007 — P007**: Confirm crowded lower chord membership and exact spelling. Retained: Retain inherited provisional chord map; do not infer additional pitches from fingering alone. Evidence: [reviewer/system_02.png](reviewer/system_02.png)

- **WEDGE-ANCHORS — P015/P016/P042/P043**: Confirm exact hairpin start and stop anchors within the bars. Retained: Use bound bar-onset wedge endpoints provisionally, retaining printed crescendo/diminuendo directions. Evidence: [reviewer/phase3_notation_final_v1.json](reviewer/phase3_notation_final_v1.json)

- **HAND-TEXT — P008/P009**: Confirm r./l. ownership through the accompaniment hand change. Retained: Retain both r. labels and following l. on lower accompaniment voice 3 at q1/4 and q5/4. Evidence: [reviewer/system_02.png](reviewer/system_02.png)

- **SEP-MARKS-LIMIT — Whole piece: 321 fingering elements; P008/P009 hand text**: Confirm authoritative fingerings and voice-bound words while using the restricted MARKS projection. Retained: Keep full XML; do not simplify it to remove export warnings. Evidence: [validation/marks_projection_review.json](validation/marks_projection_review.json), [validation/roundtrip_v1/report.json](validation/roundtrip_v1/report.json), [delivery_final/MARKS_export.json](delivery_final/MARKS_export.json)

- **VIEW-RESTS — P036–P044 upper staff; P068/P069 lower accompaniment**: Confirm high upper-staff rests after the bass-clef change and lower sixteenth rests crossing beam ink. Retained: Retain XML rest timings and current display positions; human should review/correct rest placement. Evidence: [reviewer/system_06.png](reviewer/system_06.png), [reviewer/system_07.png](reviewer/system_07.png), [reviewer/system_08.png](reviewer/system_08.png), [reviewer/system_12.png](reviewer/system_12.png), [validation/production_v1/detail_03.png](validation/production_v1/detail_03.png), [validation/production_v1/detail_04.png](validation/production_v1/detail_04.png), [validation/production_v1/detail_05.png](validation/production_v1/detail_05.png)

- **VIEW-WORDS — P022/P045/P065 expressive words**: Confirm staff placement and clearance of cresc. text near accompaniment and lower staff. Retained: Retain the current render and source-supported text; correct engraving during final human review. Evidence: [reviewer/system_04.png](reviewer/system_04.png), [reviewer/system_08.png](reviewer/system_08.png), [reviewer/system_11.png](reviewer/system_11.png), [validation/production_v1/detail_02.png](validation/production_v1/detail_02.png), [validation/production_v1/detail_04.png](validation/production_v1/detail_04.png), [validation/production_v1/detail_05.png](validation/production_v1/detail_05.png)

- **VIEW-FINGERINGS — P002/P003/P010/P035/P058/P060/P070 chord-member and substitution digits**: Confirm visually displaced fingering stacks and substitution order against the XML and print. Retained: Keep exact bound note attachments and provisional substitutions; display may suggest a nearby melodic note rather than the inner chord member. Evidence: [reviewer/phase3_notation_final_v1.json](reviewer/phase3_notation_final_v1.json), [reviewer/system_01.png](reviewer/system_01.png), [reviewer/system_10.png](reviewer/system_10.png), [validation/production_v1/detail_01.png](validation/production_v1/detail_01.png), [validation/production_v1/detail_03.png](validation/production_v1/detail_03.png), [validation/production_v1/detail_05.png](validation/production_v1/detail_05.png), [validation/production_v1/detail_06.png](validation/production_v1/detail_06.png)
