# Issue Log

This log records noteworthy project issues from 2026-08-27 onward, including how they were investigated, resolved, and prevented from recurring. Entries are ordered newest first; earlier repository history has not been reconstructed.

## Update criteria

Add an entry when an issue requires meaningful investigation or judgment and affects correctness, methodology, reproducibility, output compatibility, or workflow. Do not record trivial errors with an immediate, obvious fix.

Use sequential IDs beginning with `ISSUE-001`. Create an entry as soon as a qualifying issue is recognized, update that same entry as the investigation progresses, and do not create duplicate entries for the same issue. Use only `Open` or `Resolved` for status. In an open issue, use `Pending` for fields that are not yet known; replace every `Pending` value when the issue is resolved.

## Entry template

```markdown
## ISSUE-NNN — Short title

- **Status:** Open | Resolved
- **Opened:** YYYY-MM-DD
- **Resolved:** YYYY-MM-DD | Pending
- **Affected area:** File, workflow, methodology, or output affected.
- **Problem and impact:** What failed or could fail, and why it matters.
- **Root cause or hypothesis:** Confirmed cause, or the current hypothesis while open.
- **Chosen solution:** Implemented solution, or `Pending` while open.
- **Rationale:** Why this solution was selected, or `Pending` while open.
- **Alternatives considered:** Rejected options and why, or `Pending` while open.
- **Follow-up/prevention:** Remaining work or controls that reduce recurrence, or `None`.
```

## Recorded issues

## ISSUE-009 — WorldCom's 1999 cutoff and merger accounting break comparability

- **Status:** Resolved
- **Opened:** 2026-11-30
- **Resolved:** 2026-11-30
- **Affected area:** [WorldCom Five Forces report](company-analyses/WCOM_Five_Forces_Analysis.md), profitability baseline and growth comparisons.
- **Problem and impact:** The FY1999 annual report was filed after the historical cutoff. Available annual disclosures also mix reporting bases and recognize acquired capital and operating results over different spans in major closing years. Treating those figures as a common series would overstate what a year-end 1999 investor could infer about profitability and growth.
- **Root cause or hypothesis:** The MFS and MCI acquisitions changed the capital base near or during their closing years. The FY1998 filing also reflects the Brooks Fiber Properties pooling and reclassifies inbound international settlements.
- **Chosen solution:** Verified filing dates in EDGAR and anchored the annual baseline on FY1994–98. Labeled the earlier and later line-cost proxies by filing basis, omitted the capital-return proxy for 1996 and 1998, and left both five-year averages unavailable. Used management's pro forma comparisons alongside reported 1999 growth.
- **Rationale:** Each displayed ratio can be traced to an identified filing and reproduced. The treatment avoids implying a uniform operating history across acquisitions.
- **Alternatives considered:** Including the FY1999 annual results would cross the cutoff. Averaging the line-cost ratios across reporting bases or dividing closing-year operating income by the full acquired capital would obscure the accounting and timing differences.
- **Follow-up/prevention:** Verify filing availability and align acquisition dates with numerator and denominator periods in future historical reports.

## ISSUE-008 — Cached comment attribution was treated as verified outreach context

- **Status:** Resolved
- **Opened:** 2026-10-10
- **Resolved:** 2026-10-10
- **Affected area:** Stock Value Lens Reddit invitation drafts and attribution verification.
- **Problem and impact:** A recipient disputed the comment attributed to them in an invitation. The draft presented a cached thread association as a verified personal observation, risking inaccurate outreach and loss of trust.
- **Root cause or hypothesis:** Candidate selection matched names and nearby text in indexed thread renderings without independently verifying the exact comment permalink and author profile. The cached rendering still showed the association during recheck, but direct comment/profile retrieval failed and targeted searches found no independent confirmation. The underlying authorship discrepancy remains unexplained.
- **Chosen solution:** Withdrew the disputed invitation, replaced it with a brief correction reply, and held remaining personalized openings until exact author/text verification through a direct comment permalink. Updated the promotion plan to reflect that status; preserved research context as provisional rather than asserting authorship. No private message text or recipient conversation was committed.
- **Rationale:** Corrects the actionable drafts without arguing with a recipient or using repeated cached output as independent confirmation. Resolution concerns the outreach workflow; it does not claim that the original comment's author was determined.
- **Alternatives considered:** Repeating the cached attribution would not resolve the contradiction. Guessing another author would introduce a new unsupported claim. Continuing the product pitch in the correction would compound the trust problem.
- **Follow-up/prevention:** Verify exact comment text, author handle and permalink together before personalizing. If verification is unavailable, omit the claimed personal context and qualify the research lead separately. Remaining openings are not cleared for use. No assistant messages were sent; the canonical Five Forces skill is unchanged, so PROJECT_LOG.md does not require an update.

## ISSUE-007 — Outreach plan mixed general testing with investor demand validation

- **Status:** Resolved
- **Opened:** 2026-10-09
- **Resolved:** 2026-10-09
- **Affected area:** Stock Value Lens Reddit promotion plan, audience selection, candidate qualification and channel eligibility.
- **Problem and impact:** The launch plan prioritized builders and generic volunteer testers without establishing their fit with the owner's goal of repeat use by individual stock investors. Successful UI tasks or upvotes could therefore be mistaken for product demand. Alphaandbetausers' empty custom-rules endpoint also omitted sidebar restrictions on non-alpha/beta products.
- **Root cause or hypothesis:** Community access and available tester invitations drove distribution choices before the recurring investor job and measurement criteria were defined. The channel review did not reconcile the complete sidebar with the custom-rules endpoint.
- **Chosen solution:** Rebuilt the plan around a qualified investor cohort, a historical-research task, competing workflows, concrete first-use benefit and repeat use for a different research occasion. Demoted generic testers to usability reserves, made investor research handles a consent-dependent watchlist, rewrote posts/PMs and replaced the fixed launch schedule with evidence gates. Held alphaandbetausers pending explicit acceptance of a released-tool study and recorded the sidebar correction in the dated evidence.
- **Rationale:** Separates audience relevance, usability and recurring demand while preserving transparent product/data limits and community permission. The planning issue is resolved; actual product-market fit remains unproven until user behavior is measured.
- **Alternatives considered:** Keeping the launch calendar with a product-market-fit paragraph would preserve the audience mismatch. Treating a small retention threshold as proof would overstate the evidence. Calling the released site a beta to qualify would misrepresent its stage.
- **Follow-up/prevention:** Check sidebar, pinned guidance and custom rules together. Qualify investors before counting study results; report cohort denominators, actual research opportunities and observed versus self-reported returns. Expand distribution only after a focused repeat-use review. No website changes or messages were made; the root Five Forces skill is unchanged, so PROJECT_LOG.md does not require an update.

## ISSUE-006 — Reddit research required explicit snapshot and activity definitions

- **Status:** Resolved
- **Opened:** 2026-10-09
- **Resolved:** 2026-10-09
- **Affected area:** `company-analyses/Stock_Value_Lens_Reddit_Promotion_Plan.md` and its dated research evidence.
- **Problem and impact:** Unlabeled sidebar counts could be mistaken for membership, cached New listings could be presented as current daily activity, and visible promotional posts could be mistaken for moderator permission. These interpretations would distort community selection and posting risk.
- **Root cause or hypothesis:** Indexed Reddit surfaces have different cache ages and ranking modes. Live browser access encountered a verification challenge, preventing a current 24-hour/seven-day census.
- **Chosen solution:** Used the explicitly named `subscribers` field with provenance, saved 20-post timestamp spans and median comment counts for four candidate communities, audited the first 20 ordinary Best-feed posts for each, and distinguished observed promotional methods from permission under community rules. Marked live activity as unverified and added a live pre-post check.
- **Rationale:** Preserves an actionable, auditable plan without inventing fresh counts, conversion results or permission from surviving posts. Resolution addresses the interpretation and documentation issue; live census remains unavailable.
- **Alternatives considered:** Extrapolating daily/weekly rates from uneven snapshots would overstate comparability. Copying prohibited promotions because enforcement appears lax would not establish a permitted route.
- **Follow-up/prevention:** Recheck rules, account eligibility and current feeds before posting. Obtain actual day/week counts when live access is available. Update this entry if the same provenance issue recurs; the root Five Forces methodology is unchanged.

### 2026-10-09 follow-up — Outreach invitation scope and freshness

Added five public testing candidates with linked invitations and tailored drafts. Only two offers explicitly invite general testing DMs; three invite projects in comments. Specific DM requests to other commenters were not treated as permission for this owner. Profile comment feeds were inaccessible, so current activity and continued availability are conditions to check before outreach. Calendar and frequency recommendations distinguish public distribution, invited private contact and replies in an existing conversation. No messages were sent.

## ISSUE-005 — Website refresh needed a reproducible input-reconciliation workflow

- **Status:** Resolved
- **Opened:** 2026-10-09
- **Resolved:** 2026-10-09
- **Affected area:** Stock Value Lens data maintenance and `skills/stock-value-lens-refresh/`.
- **Problem and impact:** The static exporter could only republish an old database. An append-only price update could miss revised adjustments, mix issuer identities or pair changed price scales with older annual facts. Stooq scripted downloads returned verification HTML with HTTP 200.
- **Root cause or hypothesis:** Fetching inputs was outside the old build workflow, and adjusted histories can change retrospectively. Missing source coverage and share-basis reconciliation require explicit handling rather than assuming every ticker is current.
- **Chosen solution:** Retrieved the SEC bulk archive, used the owner's manual Stooq archive, built/validated a candidate without changing the original database, preserved unsupported records, and published verified updates. Created and installed a tested refresh skill/helper with guarded weekly and monthly modes, public review notes, durable state and rollback. Publication: Cloudflare version `e08b4eaf-184f-45d7-9673-2fab84f35b5e`; 15 live resources match build bytes.
- **Rationale:** Reuses the existing annual extraction methodology, avoids about 10 GB of SEC extraction, and makes source/freshness exceptions reproducible. Price endpoints advanced for 6,260 securities and 176 distinct issuer annual periods were added; 283 price snapshots were retained, including 101 securities from 83 adjustment-review issuers.
- **Alternatives considered:** Re-exporting the old database would not refresh inputs. Pure price appending would miss historical corrections. Automatically rescaling EPS from price ratios would invent facts. New provider substitution was deferred without confirmed access and public-use permissions.
- **Follow-up/prevention:** Use the installed refresh skill and recorded current baseline. Stooq still needs a manual download; no unattended schedule was created. The website's separate Open ISSUE-011 tracks unresolved issuer-level basis and identity/history exceptions; the root Five Forces methodology is unchanged.

### 2026-10-09 follow-up — Verified duplicate-storage cleanup

At the owner's request, removed the temporary refresh workspace, the byte-identical undated Stooq ZIP and duplicate `data.previous/` / `dist.previous/` trees. Retained one dated source archive and the consolidated pre-refresh rollback. Approximately 4.96 GiB of duplicate/temp allocation was removed; available space rose from 14.07 to 19.10 GiB. Current data/build, database, archives and rollback hashes are unchanged. Updated manifest/audit pointers and installed skill retention guidance. Original SEC/price datasets remain intact, including older price files absent from the newer archive. Evidence: `company-analyses/Stock_Value_Lens_Storage_Cleanup_2026-10-09.json`.

## ISSUE-004 — Historical coverage counts required distinct time definitions

- **Status:** Resolved
- **Opened:** 2026-10-08
- **Resolved:** 2026-10-08
- **Affected area:** `company-analyses/Stock_Valuation_Lens_Discovery_Comparison.md`, its test evidence, and coverage comparisons with competing tools.
- **Problem and impact:** Counting annual rows as years could overstate financial-history depth: the inspected snapshot contains up to 22 FCF/share rows, while the maximum distinct stored fiscal-year-label count is 20. Some periods share a year label, and gaps make endpoint spans different from observation counts. Public data-access wording also describes exported prices as daily even though the exporter reads weekly tables.
- **Root cause or hypothesis:** Coverage marketing mixes observation counts, fiscal-year labels, elapsed spans and price frequency. Multiple periods sharing a label can reflect fiscal-calendar conventions or transitions; their presence alone does not establish duplicate financial facts.
- **Chosen solution:** Inspected all 6,551 production company JSON files and the exporter, calculated row counts, distinct labels and price spans separately, verified the live catalog and representative JSON against the build, and recorded qualified coverage claims and documentation follow-ups in the audit and machine-readable evidence.
- **Rationale:** Distinct definitions and concrete company examples make the comparison reproducible without deleting potentially valid fiscal periods or promising complete history from endpoint dates.
- **Alternatives considered:** Advertising the largest raw row count as years would misstate coverage. Treating repeated labels as erroneous duplicates without inspecting their fiscal periods would be unsupported. Reusing prior documentation without checking exported records would perpetuate the price-frequency mismatch.
- **Follow-up/prevention:** Future coverage claims should include metric availability, actual period endpoints, observation counts, gaps and price frequency. The owner-authorized website release on 2026-10-08 corrected daily-price wording and added source-derived coverage displays and early AI summaries; its separate ISSUE-007 and this audit's implementation record retain verification. Provider access remains open as website ISSUE-006.

## ISSUE-003 — Ecosystem overlay duplicated Five Forces mechanisms

- **Status:** Resolved
- **Opened:** 2026-09-15
- **Resolved:** 2026-09-15
- **Affected area:** `SKILL.md` analytical sequence, canonical rows, Section 3, synthesis, implications, catalysts, lifecycle linkage, and completion checks.
- **Problem and impact:** The standalone ecosystem-control assessment repeated mechanisms already assessed through entry barriers, switching costs, distribution access, supplier power, substitutes, and rivalry. Its aggregate verdict and trend could double-count the same evidence and create inconsistent conclusions, while repeat purchasing could be misattributed to brand instead of contracts, habit, network effects, or other mechanisms.
- **Root cause or hypothesis:** Ecosystem control was added as a strategic overlay with its own eight tests and summary verdict even though its component mechanisms already had causal homes in the chain map, brand assessment, profitability analysis, and Five Forces.
- **Chosen solution:** Removed the standalone ecosystem table, score-like verdict, and control trend; reduced the canonical output to 48 rows; retained descriptive economic-control evidence in the chain map; and added explicit causal routing for participant reinforcement, governance/access/data/workflow, complementor dependence/multi-homing/external bottlenecks, and integration/value capture. Renamed the retention test and tightened brand attribution.
- **Rationale:** Routing each fact to the mechanism that affects entry, buyer or supplier leverage, substitution, rivalry, profitability, or value capture preserves useful evidence while producing one coherent force assessment and preventing duplicate scoring.
- **Alternatives considered:** Keeping the overlay but weakening its verdict would preserve duplication and ambiguity. Keeping the eight evidence rows without ratings would still expand the canonical schema and encourage repeated analysis. Removing ecosystem-related evidence entirely would discard economically relevant mechanisms.
- **Follow-up/prevention:** The completion check fixes the 48-row identities, requires chain → brand ordering, and checks causal consistency and double-counting; the internal mistakes check rejects network-effect claims based only on size or partner counts and duplicate use of brand, switching, distribution, data, or network mechanisms across force ratings.

## ISSUE-002 — Report schema mixed taxonomy, internal QA, and subject types

- **Status:** Resolved
- **Opened:** 2026-09-14
- **Resolved:** 2026-09-14
- **Affected area:** `SKILL.md` force taxonomy, required output order, company/industry adaptation, catalyst scope, and lifecycle guidance.
- **Problem and impact:** The buyer-power taxonomy placed intermediary influence under price sensitivity; canonical force definitions appeared after the output specification at the document's top heading level; and the required schema exposed an internal mistakes checklist while forcing company and stock labels onto private-company and pure-industry reports. The schema also encouraged repeated implications and under-specified how representative profitability and lifecycle evidence should be handled.
- **Root cause or hypothesis:** Successive methodology additions preserved earlier numbering and templates without a focused structural consolidation, so internal validation, reference material, and reader-facing output requirements became interleaved.
- **Chosen solution:** Placed canonical force definitions inside the Five Forces output section with correct heading hierarchy, moved intermediary influence to buyer negotiating leverage, made terminology and representative-participant rules subject-specific, converted the mistakes list to an internal completion control, consolidated implications, made catalysts request-driven, and clarified profitability and lifecycle treatment.
- **Rationale:** The revised structure keeps the full analytical coverage and evidence standards while reducing ambiguous execution, duplicated prose, irrelevant stock language, and unsupported aggregation for pure industries.
- **Alternatives considered:** Keeping the eleven-section schema and only renaming headings would not remove the reader-facing self-audit or resolve conditional sections. Splitting company and industry analysis into separate skills would reduce ambiguity but duplicate most methodology and increase maintenance cost.
- **Follow-up/prevention:** The completion check now verifies applicable-section order, subject-appropriate terminology, representative-participant treatment, canonical row identities, and conditional catalyst inclusion. Existing reports are migrated only when rerun.

## ISSUE-001 — Missing evidence and mandatory proxies were ambiguous

- **Status:** Resolved
- **Opened:** 2026-09-06
- **Resolved:** 2026-09-06
- **Affected area:** `SKILL.md` evidence conventions, participant proportions, ratings, and profitability baseline.
- **Problem and impact:** The skill used “Not found in public filings” for all evidence gaps while requiring a best proxy, a majority group, and five annual values. Literal execution could imply that inaccessible filings were inspected or encourage unsupported proportions, ratings, and averages.
- **Root cause or hypothesis:** Coverage requirements did not distinguish complete analysis of a row from availability of its requested data. Missing disclosure, source-access failure, and economic inapplicability shared an unsuitable fallback.
- **Chosen solution:** Kept every required row while adding distinct inspected-source, access-failure, and inapplicability labels; required evidence for proxies and proportions; allowed “Not assessable” for unsupported judgments; and required five comparable annual values for a five-year average. Added explicit handling of economically unsuitable capital-return metrics and public-data gaps.
- **Rationale:** Complete analytical coverage should expose evidence limitations, not imply certainty or force invented data. Explicit exceptions preserve the report structure while making provenance and calculations reviewable.
- **Alternatives considered:** Retaining one generic missing-data phrase would conceal whether sources were inspected. Mandatory proxies or default Medium ratings would imply unsupported precision. Omitting affected rows would break the required analytical coverage.
- **Follow-up/prevention:** Validation confirmed all canonical table content, 56 analytical rows, ten sections, and catalyst requirements were preserved; the skill validator and local link checks passed. Instruction walkthroughs covered a standard listed company, non-US issuer, insurer, private company, and industry, plus source-access failures, incomplete history, unsupported proportions, conflicting evidence, and unavailable upstream access. These were static checks, not live report benchmarks; future reports use the revised completion review.
