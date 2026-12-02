# Judge verdict — recorded from the independent judge's report (iteration 10)

The judge worked read-only from the contract, the journal and the manifest files. It ran no code, fetched nothing and used no git.

| # | Verdict | Evidence relied on | If FAIL: what is missing |
|---|---|---|---|
| 1 | PASS | Prompt headings for sections 1–5 at lines 5, 19, 48, 79, 182; question groups A–G present | — |
| 2 | PASS | Report `##` headings 1–10 match prompt section 5 one-for-one; part 10 points to the separate log | — |
| 3 | FAIL | Source log has 437 rows, each with http URL, publisher, access date 2026-12-02 and excerpt. The publication-date cell is not a date in many rows | 10 rows carry "n/c" or "not shown": C/C-6, C/D-1, C/D-1b, C/C-28, C/C-83, D/D-55, D/D-66, E/E-26, E/E-71, E/E-83. Two are datable from the log itself (D/D-55 = same URL as A/A-26, 2026-02-23; E/E-71 = same URL as B/B-40, c. 2025-09-22). A further 55 rows say "undated". Fix: date the 10 rows, and either date the "undated" rows or have the user accept "undated" as satisfying "date" |
| 4 | PASS (on substituted evidence) | Judge checked every report citation against the log and found none missing. `.goal/citation-check.md`: "MATCH: 10 / 10; NO MATCH: 0; UNREACHABLE: 0", with scripts and a negative control | — |
| 5 | PASS | Report line 32: one verdict, NOT VERIFIABLE FROM PUBLIC SOURCES, with quotes cited | — |
| 6 | PASS (on the stated A–B scan) | Every figure-bearing bullet and table row in sections A–B carries a tag; only untagged digit line is the table header | — |
| 7 | PASS | Formula, inputs table with low/base/high, results; arithmetic re-done by hand and holds | — |
| 8 | PASS | 18 loss-vector rows | — |
| 9 | PASS | 18 vendor rows, each cited; all cited ids exist in the log | — |
| 10 | PASS | 30 numbered questions | — |
| 11 | PASS (with caveat) | Journal iteration 10 commits and push line; status in sync. The iteration 10 entry's own commit is not evidenced | — |

**GOAL NOT COMPLETE** — criterion 3 fails; the other ten pass.

## Sufficiency of the criterion 4 transcript
Sufficient to show the 10 sampled excerpts are on the live pages. Limits: not the judge's own fetch (the substitution was noted by the executor and not confirmed by the user); no raw script output in the transcript; the seeded draw and the worker's independence cannot be confirmed by the judge; it tests presence only, not whether an excerpt supports its claim. The user should accept this substitution explicitly or re-run the check.

## Integrity concerns (spot-check of about 40 report claims)
Most claims checked are supported by their excerpts. Exceptions:

1. Annual-report figures cite a row that does not contain them (disclosed in the report): the A3 financial table cites A/A-2a, A/A-3a, A/A-4a, A/A-5a.
2. Other [VERIFIED] or cited figures with no supporting excerpt (not disclosed): Charles Onum's appointment date and Dangote post [A/A-2g–2i]; India "above 0.6%" [C/C-43]; "$482 a unit" [E/E-6]; "(Bermuda) owns 60%" [A/A-2c–2e]; "₦500,000" and "five years" [D/D-26]; Law360 "$12m" and the excerpt not naming MRS Holdings [A/A-27a/b]; "₦1,079.9m" loss on disposal; Chief Security Officer resignation date; "₦2.6bn" and "2013" [B/B-7]; "150 million litres" and Apapa terminal [B/B-6]; Zambia "0.5% petrol / 0.3% diesel" [C/C-41]; methanol and NNPC [A/A-32].
3. Wrong or weak row cited: "over 2,000 stations" cites A/A-23 (B/B-18 has it); diesel ₦1,780 cites C/C-52b (C/C-52b2 supports it); 45,000-litre load cites D/D-11 (figure is in C/C-67); vendor-table details for Streamax [E/E-86], Galileosky [E/E-9], Technoton [E/E-18], DEZIDATA [E/E-19] are not in the cited excerpts.
4. Negative claims tagged [VERIFIED] ("no numeric tolerance" [C/C-26]; "MRS Transport does not appear as a related party") rest on the author's reading, not an excerpt.
5. Untagged MRS figures outside sections A–B: executive summary (5,000 / 1,300 / 305 trucks), part 4 table, loss-model cross-check (643.44 million litres, ₦5.87bn) carry citations but no tag.
6. Loss-model low case states 33% but calculates with one-third (2,400 vs 2,376 affected trips). Immaterial.
7. Criterion 11 git evidence is summarised, not verbatim.
8. Earlier journal entries lean on worker reports; the judge gave them no weight.
