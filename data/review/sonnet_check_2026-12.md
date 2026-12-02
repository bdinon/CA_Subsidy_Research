# Sonnet accuracy check: deadline refresh 2026-12

Check date: December 2, 2026. Subject: branch `deadline-refresh-2026-12` (PR #2), patch file `data/review/audit_patches/deadline_2026-12.jsonl` (50 lines: 27 confirmed, 22 corrected, 1 unverifiable), run by a Sonnet model and pushed December 1, 2026 at 14:11 UTC. `python scripts/apply_audit.py --dry-run` on the branch: 50 applied, 0 rejected, 108 field changes.

Method: the original records came from `data/programs.json` on the branch. Each sampled record was rechecked from official sources before Sonnet's line was read closely. The source checks were split across four research subagents. They were given only the original records, not Sonnet's patch lines or summary. I reran two disputed points myself (Santa Ana RFP page reachability, SHRA funds notice and its upload time). Grades follow the routine's definitions. Only material errors count toward the error rate.

## Sample (15 of 50)

Corrected lines (8, the cap; picked to cover 6 counties plus statewide and to include the records where the deadline type was hardest to judge):
- 13a9c2c042 Contra Costa PLHA (closed out on a County FAQ)
- 62fad77d98 Contra Costa HOME and CDBG-Housing NOFA (CHDO date conflict)
- 247db77da2 San Joaquin HHAP-6 local NOFA (passed deadline)
- 6e33f1967b Menlo Park BMR Housing Fund NOFA (passed deadline)
- 64db10b2dc San Diego County HCDS NOFA 2026-03 (passed deadline, award figures rewritten)
- b9057c1e22 Riverside Prohousing and PIP (expiration date replaced by a submit-by date)
- 8fd8dede09 Elk Grove Affordable Housing Fund (fee effective date moved out of next_deadline)
- 5b8681f9c7 CTCAC 9% LIHTC (draft 2027 schedule)

Confirmed and unverifiable lines (7; picked for near-term deadlines, RFQ vs RFP risk, and county spread):
- c4c3170fac City of San Diego CDBG FY2028 (RFQ and RFP dates, release vs submit risk)
- 68e0dc751f Huntington Beach CDBG and HOME (December 10, 2026 deadline)
- e323261aa8 Santa Ana RFP 26-004A (quarterly deadlines, PlanetBids addenda)
- dc4482720d SHRA Multifamily Lending Program (recheck item, January 4, 2027 pre-application)
- 3b88b743dc Marin ADU and JADU fee waiver (December 31, 2026 expiration)
- 4cdfecda64 AHSC (statewide no_open_round)
- c3e0077f15 Thousand Oaks CDBG (the only unverifiable line)

Not sampled: the other 35 lines, including 4485177ae3 (CDLAC) and four CTCAC 4% and state credit records that rely on the same draft schedule as 5b8681f9c7.

## Results

| record_id | Sonnet result | My finding | Grade | Reason | Sources |
|---|---|---|---|---|---|
| 13a9c2c042 | corrected: no open round, PLHA not in FY 2027/28 NOFA | Same. County FAQ of November 25, 2026: "None of the above funding sources listed are available in the current NOFA." | correct | Matches FAQ and State and Local Funds page | ca-contracostacounty3.civicplus.com/8702; DocumentCenter/View/93409; View/92778 |
| 62fad77d98 | corrected (cycle_notes): December 7, 2026 5:00 PM stands; CHDO date conflict noted | Same. NOFA, Guidelines Appendix and TA slides say CHDO certification due December 7; web pages say December 17 | correct | Deadline right, conflict correctly flagged | civicplus /8695, /8702, /8750, /4881; View/92778, 93025, 93101, 93409 |
| 247db77da2 | corrected: no open round, HHAP-6 closed November 20, 2026 | Same. No extension, awards or HHAP-7 posted; Dec 8 BOS agenda not yet out | correct | Matches NOFA and Neighborhood Preservation page | sjchsa.org HHAP6 Application FINAL 10.27.26.pdf; sjchsa.org Neighborhood-Preservation; sanjoaquincountyca.iqm2.com |
| 6e33f1967b | corrected: no open round, closed November 20, 2026 | Same. NOFA also says leftover BMR funds go over the counter after the NOFA, subject to Commission and Council | minor | Over-the-counter note missed; no effect until awards in spring 2027 | menlopark.gov .../Housing/NOFA; 2026-rfp-draft-nofa-announcement.pdf |
| 64db10b2dc | corrected: no open round, NOFA 2026-03 closed November 19, 2026 | Same. HCDS page: "there are no active Notices of Funding Availability"; fund split unchanged | correct | Matches page and NOFA PDF | sandiegocounty.gov .../di-nofa.html; NOFA_2026-03 PDF |
| b9057c1e22 | corrected: March 31, 2027 11:59 p.m. PIP Round 5 due; designation must be held by then | Same date and terms. Also: Riverside was unfunded and deprioritized in PIP Round 4, and Round 5 gives priority to jurisdictions not previously funded | minor | Deadline and award cap right; prior-award priority not noted | hcd.ca.gov/funding/pip; pip-nofa-5.pdf; pip-round-4-awardee-list.pdf; Prohousing designated-jurisdictions; Riverside Legistar API |
| 8fd8dede09 | corrected: no open round, January 1, 2027 fee date moved to cycle_notes | Same. No fund RFP in Council RFP reports through November 4, 2026; Resolution section 7 effective January 1, 2027 | correct | Fixes the date-type error; HTML pages still 403 | elkgrove.gov attachments 09-23-26-8-2.pdf, 10-14-26-7-5.pdf, 10-28-26-7-3, 11-18-26-7-3 |
| 5b8681f9c7 | corrected: March 30, 2027 (draft), Round 2 July 27, 2027 | Same. Draft PDF dated November 17, 2026; schedule is item 3 on the December 9, 2026 agenda | correct | Matches draft schedule, labeled draft | treasurer.ca.gov/ctcac/meeting/index.asp; 2027 draft schedule PDF; CTCAC_Agenda_12-9-26.pdf |
| c4c3170fac | confirmed: RFP proposals due January 15, 2027 5:00 pm | Same. RFP released December 7, workshop December 8, questions January 12 | correct | Submit-by date correctly separated from RFQ, release and question dates. Existing text says Council "April to June", timeline says "April or June (Tentative)" (pre-existing, minor) | sandiego.gov/cdbg; fy28 NOFA timeline PDF; attachment 4 timeline; RFQ Q&A and FAQ PDFs |
| 68e0dc751f | confirmed: December 10, 2026 5:00 p.m. | Same, no change posted | correct | Matches City page | huntingtonbeachca.gov CDBG and HOME page |
| e323261aa8 | confirmed: January 11 and May 3, 2027, 4:00 p.m. | Same in RFP PDF. City RFP page opened (200) on recheck; PlanetBids addenda unreadable | correct | Dates right. The November 30, 2026 question deadline in the text has passed (minor, not first date) | storage.googleapis.com RFP 26-004A PDF; santa-ana.gov/affordable-housing-requests-for-proposals/ |
| dc4482720d | confirmed: January 4, 2027 pre-application stands; SHRA "not accepting pre-applications", no 2027 funds notice | As of December 2: SHRA page says "accepting pre-applications until January 4, 2027" and links a December 1, 2026 funds notice (City HOME $2.7M, HTF $1.3M, MIH $1.3M, PLHA $2.9M). WordPress shows the notice uploaded December 1, 2026 21:55 UTC, after Sonnet pushed at 14:11 UTC | correct | Accurate at run time; site changed later that day. Update recommended below | shra.org multifamily page; Funds-Available-12-1-26.pdf; shra.org wp-json media (date_gmt); Legistar 2026-01589 staff report and API |
| 3b88b743dc | confirmed: rolling until December 31, 2026 | Same. No extension on BOS agendas through November 12; no December meeting posted | correct | Matches Board letter and PrimeGov | marin.granicus.com MetaViewer meta_id=1365949; marincounty.primegov.com API and agendas |
| 4cdfecda64 | confirmed: no open round as of December 1, 2026 | Same. Round 10 awards at December 16, 2026 Council; no Round 11 materials | correct | Matches SGC and HCD pages | sgc.ca.gov/grant-programs/ahsc/; hcd.ca.gov/funding/ahsc |
| c3e0077f15 | unverifiable: City CDBG page Cloudflare-blocked | Same. toaks.gov/cdbg 403 to curl and WebFetch; PrimeGov agendas readable but silent on the 2027-28 window; Ventura County consortium notice readable via venturacounty.gov wp-json but covers County applications (due December 18, 2026), not the City window | minor | Unverifiable is right since the only page holding the date is blocked. Sonnet said the County portal returned 403; it is readable by another route, and the County HOME dates could have gone in the note | toaks.primegov.com API and staff report; venturacounty.gov wp-json pages 187, 558, 559; vcportal FY 2027-28 hearing notice |

## Error rate

- Records graded: 15 of 15 (none left ungraded).
- Material errors: 0.
- Minor issues: 4 (6e33f1967b, b9057c1e22, c3e0077f15, e323261aa8), plus one pre-existing wording issue (c4c3170fac).
- Error rate: 0 / 15 = 0 percent. Baseline from earlier Opus spot-checks: 10 to 15 percent.

With 15 records, zero errors still allows a true rate up to about 18 percent at 95 percent confidence (upper bound of a binomial interval). The sample cannot show Sonnet beats the baseline, only that it is not clearly worse. Every sampled line kept release, question, RFQ, hearing and expiration dates out of the submit-by position, which is the failure mode this check was most concerned with. No invented or unopened URLs were found. Every cited source opened.

## Recommendation

Keep the monthly deadline refresh on Sonnet. Re-run a check of this size every few months, or after any prompt change, so the evidence builds past 15 records.

## Corrected patch lines

None. There were no material errors.

## Advisory update (not an error, do not count)

The SHRA page and funds notice changed after the run. Records dc4482720d, 3038f76416 and 77c3590bb3 now say SHRA is not accepting pre-applications and no 2027 funds notice is posted. That is out of date. Suggested line for dc4482720d, for the owner to add after merge or in the January run. Not applied, and not added to the patch file.

```
{"record_id": "dc4482720d", "result": "corrected", "set": {"next_deadline": "Pre-applications due January 4, 2027 (Builder's Patch). SHRA page as of December 2, 2026: \"SHRA is accepting pre-applications until January 4, 2027\"; December 1, 2026 funds notice: \"Preapplications are due January 4, 2027\". Invited full applications due March 1, 2027; environmental clearance May 3, 2027; SHRC June 23, 2027; Board/Council June 29, 2027. Second 2027 round: pre-application July 1, 2027, full application September 1, 2027, environmental clearance November 16, 2027, SHRC January 19, 2028, Board/Council January 25, 2028. 2027 schedule is Exhibit C to Legistar 2026-01589 (Council hearing November 10, 2026; action not yet posted in Legistar as of December 2, 2026). Phone (916) 440-1393.", "typical_award_size": "December 1, 2026 funds notice, City of Sacramento: HOME $2,700,000 (pending final 2027 federal budget), Housing Trust Fund/Workforce Housing $1,300,000, Mixed Income Housing/Workforce Housing $1,300,000, PLHA $2,900,000. Applicants request gap funds without naming a source; federal funds carry BABA."}, "reason": "SHRA posted a December 1, 2026 funds notice and opened pre-applications through January 4, 2027 after the December 1 run.", "sources_checked": ["https://www.shra.org/multi-family-housing-financing-lending-resources/", "https://www.shra.org/wp-content/uploads/2026/12/Funds-Available-12-1-26.pdf", "https://sacramento.legistar1.com/sacramento/attachments/b639506a-463c-4f02-bf49-721d87c1fe44.pdf"]}
```

The typical_award_size above replaces the June 1, 2026 figures. Merge it with any other text in the existing field before applying. The same notice gives County figures (HOME $2,500,000, HTF/Workforce $1,900,000, Affordable Housing Program/Workforce $8,500,000, PLHA $0) for the County SHRA records.

## Site access notes from this check

- Ventura County CEO community development pages open through venturacounty.gov/county-executive-office/wp-json/wp/v2/pages/{id} (187, 558, 559); vcportal.venturacounty.gov PDFs open with curl.
- Thousand Oaks PrimeGov staff reports download through toaks.primegov.com/api/compilemeetingattachmenthistory/historyattachment/?historyId=.
- shra.org wp-json media listing gives date_gmt for uploads, useful for dating notices.
- santa-ana.gov RFP page returned 403 once and 200 on retry on December 2, 2026.
