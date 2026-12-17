---
name: company-research-enrichment
description: Build or enrich a deduplicated database of real estate developers, construction companies, and EPC firms by Indian state or city, including leadership, contact details, project intelligence, and sustainability evidence.
---

# Company research and enrichment

Execute the four phases below for the requested geography and company scope. Continue existing records when a master database is supplied. Perform only the phases requested; otherwise use all four phases.

## Sequential execution and phase gates

Run the operation across the full scoped company list in this order: Phase 1 → Phase 2 → Phase 3 → Phase 4. Complete and validate each phase before beginning the next. Finish Phase 1 for the entire scoped list before enriching any contacts; apply the same rule to subsequent phases. Internal research batches are permitted, but completing one batch does not authorize advancing that batch to the next phase while the current phase remains unfinished for the rest of the list.

At each phase boundary:

1. Check every scoped record against that phase's completion criteria. Finish pending research and validation before advancing.
2. Save the phase output, evidence, confidence levels, duplicate decisions, and unresolved-items log to the chosen destination.
3. Record the phase status and counts of completed records, documented exceptions, and pending records. Missing-value markers count as documented exceptions only after the required research has been attempted and the reason recorded; they must not conceal unprocessed records.
4. Mark the phase complete only when no required work for that phase remains pending. Report the saved result and any documented exceptions, then continue automatically to the next phase without asking for routine approval.

Keep the current phase open if a required source, tool, or decision prevents its completion. State what remains and what would unblock it; continue independent work within that phase. Resume interrupted runs from the earliest incomplete phase using the saved checkpoint. When the user requests only selected phases, apply these gates to the selected phases in their normal order and validate any prerequisite data supplied from earlier phases.

## Excel workbook update after every run

Provide one updated, downloadable `.xlsx` workbook after every research run, including partial runs, blocked runs, and runs with no new findings. Use modern Excel `.xlsx`, not legacy `.xls`. The separate Apollo upload CSV below is an additional deliverable; the workbook remains the complete master. A run is one execution session or research batch producing a progress handoff; exporting a partial workbook does not satisfy a phase gate.

Read [references/workbook.md](references/workbook.md) before creating or updating the deliverable, and use the available spreadsheet-authoring skill and tools. Sheet 1 must be `Dashboard`, sheet 2 must be `Master`, and all supporting data must remain in the same workbook. Start the complete workbook structure in Phase 1 and preserve it across runs. Keep `company-research-enrichment.xlsx` as the latest cumulative deliverable and retain timestamped workbook snapshots. Resume from the latest authoritative checkpoint.

At each handoff, link the workbook and state the current phase, changes, blockers, and remaining work. Record a no-change run explicitly. Preserve prior verified values unless evidence supports a correction. If export fails, retain the checkpoint and report the failure; claim delivery only after the workbook exists and has been validated.

## Separate Apollo contact upload CSV

Read [references/apollo-export.md](references/apollo-export.md) when exporting identified contacts. After the Phase 1 completion gate, generate `apollo-contacts-upload.csv` for named contacts with a resolved company association and official company domain. Export it alongside the Excel workbook on that and subsequent runs. A missing individual email must not delay this export: leave Email blank for later enrichment. Refresh available individual emails after Phase 2 and in subsequent runs without changing the phase order.

Use the bundled header template at [assets/apollo-contacts-template.csv](assets/apollo-contacts-template.csv). Populate only First Name, Last Name, Company Name, Email, and Company Domain by default. Email means the named person's attributable business email, never a company routing mailbox. Preserve other template columns as blank unless the user requests them. The reference defines name handling, domain normalization, deduplication, review exclusions, and validation. Generating this file does not authorize uploading it into Apollo or consuming enrichment credits.

## Establish scope

Use the conversation and existing database to determine the target state/city, company types, and output destination. Ask for the geography if missing. Use the user-supplied ICP in [references/icp.md](references/icp.md) for leadership discovery and contact qualification. Read it before Phase 1 contact research. Apply later user changes to the criteria, retain the criteria version used for each match, and reassess affected contacts rather than silently preserving obsolete matches.

Aim for comprehensive discovery using company databases and directories, supplemented by official sources. Record databases searched, filters, access limitations, and coverage gaps. Describe results as companies found within that coverage; claim an exhaustive list only when supported by a defined authoritative universe.

## Company identity and duplicate control

- Write company names in ALL CAPS; normalize whitespace and punctuation consistently while preserving the official legal name. Preserve URLs and email addresses in their appropriate format.
- Store aliases, abbreviations, trading names, and former names against the same entity.
- Before creating a record, compare normalized website domains, legal names, aliases, registration identifiers where available, and addresses. Investigate ambiguous matches rather than merging on name alone. A shared group website does not establish that two entities are identical.
- Assign each distinct legal company a permanent code: two-letter state code + three-letter city code + sequential number, for example `MHMUM001` for Maharashtra, Mumbai, company 001.
- Base new codes on verified headquarters location. Maintain a state/city code lookup and reuse established codes; Maharashtra is `MH` and Mumbai is `MUM`. Resolve code collisions before use.
- Allocate the next unused number within the state/city prefix across the full master database. Pad to at least three digits; continue with `1000` after `999`. Never recycle codes.
- If HQ is unresolved, retain the candidate with a temporary tracking reference and defer its permanent company code. Continue research on resolved companies.
- Once assigned, retain the company code even if HQ changes. Record the updated address separately.
- Record additional offices under the same company. Give legally distinct subsidiaries separate codes and link their parent company code.
- If duplicate records already have codes, retain one canonical code and keep a redirect from the retired code so linked records remain traceable.

## Evidence and confidence

For each material field, retain its value, confidence, source URL(s), date checked, and verification notes. Apply confidence separately to website, HQ, segment, leadership role, contact detail, financial figure, project detail, and sustainability claim. A single company-level score is insufficient.

| Confidence | Evidence standard |
| --- | --- |
| HIGH | Clear, current evidence from an authoritative source, with corroboration where needed. For HQ, the official website explicitly identifies headquarters and Google Maps business details agree. |
| MEDIUM | A credible source supports the value, but corroboration or current status is incomplete. |
| LOW | The value is inferred, outdated, weakly sourced, or conflicts across sources. Flag for review. |

Use `NOT FOUND` for information not located after research and `NOT APPLICABLE` when the field does not apply. Leave confidence unassigned for absent values. Record inaccessible checks explicitly rather than claiming verification. Distinguish source publication dates from research dates and add an as-of date for time-sensitive values.

For conflicts, retain competing values and sources in notes, explain the selected value, and lower confidence until resolved. Independent corroboration means distinct evidence, not directories repeating the same claim.

## Phase 1 — Discovery and mandatory company details

1. Search company databases and directories for the selected geography. Deduplicate candidates and match each to its official website.
2. Capture company code when assignable, official legal name, website, segment (`COMMERCIAL`, `RESIDENTIAL`, `EPC`; multiple values allowed), HQ city/state/full address, and other offices.
3. Verify website identity against company name, address, contact information, and business activities. Resolve similarly named companies before treating a domain as official.
4. Find the HQ address on the official website, then double-check it in Google Maps. Compare business name, address, website, and phone number; save the Maps listing URL and check date. Distinguish headquarters, registered office, branch office, sales office, and project site. A Maps listing alone does not establish HQ status.
5. If Google Maps is inaccessible, flag the HQ check as incomplete and keep HQ confidence at MEDIUM or LOW according to available evidence. Never label an unchecked address Maps-verified.
6. Collect leadership names, current designations, and profile URLs. Prefer the official website; use credible listing websites and directories second. Record evidence of current employment where available.
7. Identify leaders or decision-makers matching the attached ICP, with matched persona(s), matching title, match reason, criteria version, and confidence. Keep the company's segment separate from a contact's ICP fit. Search both central leadership and regional or city leadership in the scoped operating regions; record each person's responsibility using the mapping rules below.

Phase completion: every discovered candidate has an identity disposition (canonical company, duplicate linked to a canonical record, or unresolved candidate). Every retained company has mandatory fields populated or explicitly marked missing, with field-level evidence and HQ verification status. Leadership research covers central and scoped regional roles, and each identified contact has an ICP disposition and responsibility mapping or a documented unknown. Log regions where no qualifying leader was found after research. Once this gate passes, generate the separate Apollo CSV from eligible named contacts and document exclusions; keep unresolved records in the workbook.

## ICP and regional responsibility mapping

One company may have multiple leaders for different regions. Keep one company record and one contact identity per person per company. Represent each distinct current responsibility in the `Contact Assignments` sheet; multiple assignments may link to the same contact. Separate legally distinct subsidiaries according to the company identity rules.

Keep these concepts separate: company headquarters, a person's office or base location, the company's operating footprint, and the region the person actually oversees. Neither HQ nor a person's location establishes decision-making coverage. Preserve the exact published title, including regional qualifiers; a regional CEO must not automatically become the company-wide CEO.

For each assignment, capture:

- Stable assignment ID, contact ID, company code or temporary reference, exact title, and function.
- Matched ICP persona(s), matched title or function, match type (`LISTED TITLE`, `FUNCTIONAL EQUIVALENT`, or `ADJACENT RELEVANT ROLE`), relevance reason, supporting evidence, qualification status (`CONFIRMED` or `PROVISIONAL`), ICP version, and ICP confidence. Apply the non-exhaustive search and inclusion rules in the ICP reference to related roles outside the supplied titles.
- Responsibility scope: `COMPANY-WIDE`, `REGIONAL`, `STATE`, `CITY`, `BUSINESS UNIT`, `PROJECT`, or `UNKNOWN`.
- Source's exact region label, normalized coverage cities/states/regions, and business unit or project where relevant. Normalize Bangalore/Bengaluru to one city for matching while retaining the source wording.
- Person's base city/state as separate fields; reporting manager only when evidenced.
- Current or historical status, effective dates where available, scope evidence URL(s), date checked, responsibility confidence, and verification notes.

Use the official leadership/team pages, regional office pages, and announcements first, followed by credible listing profiles or corroborated professional profiles. Assess title, employment, ICP match, and regional scope independently. An evidenced title can have HIGH confidence while its coverage remains UNKNOWN. Preserve broad source labels such as South India without inventing an exact city list. Record explicitly evidenced multi-region coverage in the same assignment; create separate assignments for distinct roles or business-unit responsibilities.

Example: a company headquartered in Bengaluru has an overall head based there and a different CEO responsible for Chennai. Link both contacts to the same company code. Record the overall head as COMPANY-WIDE only if supported, and record the Chennai leader's exact title with CITY or REGIONAL scope according to the source. Keep Chennai responsibility separate from that person's base location. Regional leadership does not create another company code.

For region-specific output, show contacts with evidenced coverage of that region and distinguish relevant company-wide leaders from local heads. Keep UNKNOWN coverage in a review group; avoid presenting a title or location match alone as verified regional authority. Overlapping central and regional leadership is valid and should remain visible.

## Phase 2 — Contact enrichment

For each relevant leader or ICP contact, capture full name, current designation, company code, business email, phone, and LinkedIn URL. Record confidence, source, check date, and verification status separately for each contact detail.

- Distinguish direct numbers from company switchboards.
- Distinguish published emails, technically verified emails, and inferred email patterns. A plausible pattern is not a verified email.
- Confirm LinkedIn identity against employer and role; flag stale or uncertain employment.
- Maintain one contact record per person per company, retaining role changes and aliases as needed.
- Link enriched details to the existing contact ID and preserve all responsibility assignments. Attribute region-specific office numbers to the appropriate assignment and distinguish them from personal direct numbers. Do not repeat paid enrichment merely because one contact has multiple regional assignments.

Phase completion: each target contact has enriched fields or explicit missing-value markers, plus provenance and verification status. Link unresolved candidates only by their temporary reference until a permanent company code is assigned.

## Phase 3 — Company and project intelligence

Capture company market capitalization for publicly listed entities with currency, source, and as-of date. Use `NOT APPLICABLE` for unlisted companies; parent-company market cap must be labelled as belonging to the parent.

Record operating states, cities, and regions. Record business segment percentages only with a stated basis (revenue, project count, or project area), reporting period, and source. Label calculated or estimated values and retain the underlying inputs; otherwise mark the split `NOT FOUND`.

For each major project, record:

- Company code, project name, and location.
- Segment and company role: developer, contractor, or EPC provider.
- Size, original unit, and area in square feet where available. Distinguish land area, built-up area, saleable area, and other measures; label conversions.
- Status: planned, ongoing, or completed, with the source date.
- Source URLs and field-level confidence.

Phase completion: researched company metrics and major projects are linked to their companies, and every number has a unit/basis, date where relevant, and supporting evidence or an explicit missing marker.

## Phase 4 — Sustainability intent and evidence

Search company websites, sustainability reports, company announcements, and news for sustainability declarations, initiatives, commitments, and dated targets. Retain the claim, source, publication date, and confidence.

For IGBC, LEED, or WELL projects, record company code, project name/location, certification system, level, status, certification date where available, source, and date checked. Preserve the source's exact status alongside a normalized status such as registered, precertified, or certified.

Prioritize certification-body records where accessible. A company statement can support a reported claim, but only corroborated certification evidence should be labelled verified. Keep targets and registrations distinct from achieved certification, and check that the project and company role match.

Phase completion: each sustainability finding is classified as a stated intent, reported initiative, or certification claim with its verification status and supporting evidence. Mark absence of findings as `NOT FOUND`, not proof of no sustainability activity.

## Deliverable and final checks

Provide the Excel workbook and, after the Phase 1 completion gate, the separate Apollo contact CSV at the user's chosen destination. Validate the Dashboard, Master, and all supporting sheets using the workbook reference, and validate the CSV using the Apollo export reference. Keep company codes, contact IDs, assignment IDs, sources, confidence, and research checkpoints consistent throughout the workbook. Report CSV rows exported, rows with individual emails, and records held for review.

Before delivery, check unique company codes, alias matches, subsidiary relationships, linked-record integrity, ALL CAPS company names, HQ Maps check status, and field-level confidence. Surface unresolved identities, conflicting HQ/website details, and coverage gaps. Report companies found, duplicates consolidated, contacts enriched, and outstanding verification work. Research and enrichment alone do not authorize outreach to contacts.
