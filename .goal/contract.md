# Goal Contract — MRS tanker fleet and fuel-shrinkage research
Goal: Prepare a detailed research prompt on MRS (Nigeria) logistics, tanker fleet and fuel shrinkage, run it, and deliver a sourced report.
Confirmed: 2026-12-02T15:05:10Z by user (riaan) via in-session question; primary focus: MRS Holdings / group
Iteration cap: 10
Destructive actions: none planned. No contact with MRS or any third party; no external sends. Git push only to branch claude/mrs-fleet-research-1u2n5w.

| # | Criterion (binary) | Evidence source | Baseline [tag] |
|---|---|---|---|
| 1 | `research/mrs-research-prompt.md` exists and contains sections 1–5 (objective, inputs, evidence rules, research questions A–G, output format) | file + heading grep in journal | Draft exists [VERIFIED] |
| 2 | `research/mrs-fleet-research-report.md` exists and contains all 10 output parts listed in prompt section 5 | heading grep in journal | Absent [VERIFIED] |
| 3 | `research/mrs-source-log.md` exists; every numbered source has URL, publisher, date, access date and a verbatim excerpt | file inspection by judge | Absent [VERIFIED] |
| 4 | Every [VERIFIED] or [SINGLE-SOURCE] claim in the report cites a source-log number; judge re-fetches 10 randomly chosen citations and at least 9 excerpts match the live page | judge re-fetch transcript | 0 [VERIFIED] |
| 5 | The report states exactly one verdict on the 3,500-truck claim (CONFIRMED / PARTIALLY SUPPORTED / CONTRADICTED / NOT VERIFIABLE) with the quotes relied on | report section + judge check | Claim is [UNVERIFIED] |
| 6 | Report contains no untagged figure about MRS (judge scans sections A–B; zero untagged numbers) | judge scan | n/a |
| 7 | Loss model present with low/base/high cases, formula and an inputs table where each input is sourced or flagged | report section | Absent [VERIFIED] |
| 8 | Loss-vector → control mapping table covers at least 10 loss vectors | table row count | Absent [VERIFIED] |
| 9 | Vendor landscape table names at least 8 vendors, each with a source-log citation | table row count + citations | Absent [VERIFIED] |
| 10 | Discovery agenda lists at least 20 questions for MRS | count | Absent [VERIFIED] |
| 11 | All deliverables and `.goal/` are committed and pushed to `claude/mrs-fleet-research-1u2n5w` | `git log` and push output in journal | No commits [VERIFIED] |

Known limit: research is restricted to public sources reachable from this session's network policy. Paywalled or blocked sources are recorded as [DATA UNAVAILABLE], not worked around.
