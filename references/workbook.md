# Excel workbook specification

Deliver one cumulative `.xlsx` workbook after every run. All research data, evidence, summaries, and controls belong in that workbook. Also deliver the separate Apollo contact CSV after the Phase 1 completion gate, following [apollo-export.md](apollo-export.md); this minimal import file supplements the complete workbook. Retain timestamped snapshots separately for recovery. Use spreadsheet-authoring tools that preserve formulas, Excel tables, hyperlinks, formatting, and the requested interactions.

## Sheet order and contents

| Order | Sheet | Contents |
| --- | --- | --- |
| 1 | Dashboard | Summary, interactive search and filters, filtered results, and navigation to details. |
| 2 | Master | Complete flattened company/contact/responsibility view covering all four phases. |
| 3 | Companies | One canonical row per company with identity, headquarters, website, segments, operating regions, company size measures, confidence, and research status. |
| 4 | Contacts | One row per person per company; names, exact titles, emails, phones, LinkedIn, verification, and provenance. Start in Phase 1. |
| 5 | Contact Assignments | One row per distinct responsibility assignment; regional scope, functions, ICP matches, reasons, evidence, and confidence. |
| 6 | Projects | Project-level facts, size measures, status, company role, sources, and confidence. |
| 7 | Sustainability | Company intent and project certification records, evidence, status, and confidence. |
| 8 | Evidence | Record ID, field, observed value, source URL, publication/as-of date where relevant, check date, confidence, and notes. |
| 9 | Run Status | Run identifier, timestamp/timezone, geography, current phase, all phase statuses, counts, changes, exceptions, blockers, and next action. Keep run history. |
| 10 | Lookups | State/city codes, persona and filter values, ICP version and criteria, metric definitions, and size thresholds if supplied. |
| 11 | Review | Unresolved identities, coverage gaps, conflicting values, missing regional leaders, pending checks, and duplicate-code redirects. |

Create all sheets from the first run. Keep unstarted phases visibly marked `NOT STARTED` and their fields `NOT RESEARCHED`; use `NOT FOUND` only after attempted research. Numeric columns should remain numeric: store missing-value status in a companion status column rather than mixing status strings into numeric cells.

## Dashboard — first sheet

The first sheet must be a working dashboard with a searchable results area, not just static charts or decorative filter labels.

- Show scope, last update, active phase, phase progress, and data coverage. Display distinct company and contact counts, regional assignments, verified emails/phones, projects, certifications, and unresolved items. Distinguish recorded sustainability claims from verified certifications.
- Provide a free-text search control covering the complete recorded dataset: company name/code/aliases, website/HQ, contacts, exact titles, functions/personas, responsibility regions, projects, sustainability records, and research notes. Build a search index from supporting sheets so details absent from the flattened display remain searchable. Expose links to matching details.
- Provide combinable filters for company, function/ICP persona, title, segment, HQ city/state, contact coverage region, responsibility scope, company size, confidence, contact availability/verification, project status, certification system/status, and research phase/status. Treat HQ and responsibility region as separate controls.
- Provide numerical minimum/maximum filters for available size metrics, with metric, unit, and as-of date clearly identified. Include headcount, revenue, development/project area, and market cap where available and relevant. Research additional size measures in Phase 3 with sources and confidence; before then mark unavailable metrics `NOT RESEARCHED`. Keep company-wide development area separate from individual project area and label revenue currency/period.
- Use user-supplied size tiers when present. Without defined thresholds, allow filtering by raw measures and show `UNCLASSIFIED` for tier; do not invent small/medium/large bands or infer size from missing values.
- Include an `ALL` option, visible active criteria, and clear reset instructions. Search and filters must work together, and displayed counts and results must respond to the active selection. Show a readable no-results message.
- Use formulas and validated input cells for search and filtering, plus native Excel tables and PivotTables/slicers where supported. Choose functions compatible with the target Excel version; if unspecified, target current Microsoft 365 Excel and state that requirement in a short usage note. Rebuild lookup lists, search indexes, formulas, and dashboard summaries from the full cumulative data after each run. Clearly identify any refresh action required for pivots.
- Verify that chosen authoring tools can export the required controls. If a particular widget is unsupported, implement functional formula/dropdown controls instead. Do not present a static mockup as interactive. Keep the workbook macro-free unless the user requests macros.
- Make the result area show company identity, size, matched contact/function, responsibility region, confidence, and links into Master and supporting records. Use a clear dashboard layout with compact charts only where they add meaning.

## Master — second sheet

Create an Excel Table with filters on every column, frozen headers and identity columns, readable widths, and wrapped notes. Include every company, including companies with no contacts, and all discovered contacts including provisional leads.

Use one row per company/contact/responsibility assignment. Include a company-only row when no contact exists, and a contact row with UNKNOWN scope when no assignment is established. Preserve stable company, contact, and assignment IDs. Repeat company facts for convenience without creating additional company identities.

Include company identity and aliases, website and HQ verification, segments, operating footprint, size metrics and units/dates, contact details and exact title, functions and ICP criteria/match status, regional responsibility and base location, per-field confidence, sources/check dates, phase status, and review notes. Include project and sustainability summaries with IDs and hyperlinks into their full detail sheets. All detailed records and field-level evidence must remain accessible through those links; summaries must not discard details.

Avoid joining every project to every contact, which would multiply unrelated rows. Company-level projects and certifications remain in their own sheets. Dashboard totals must count distinct entities using IDs, not repeated Master rows, and avoid summing repeated company size values across contacts.

### Living company description

Add `Company Description` and `Description Updated` columns to Master, with the canonical description also stored in Companies. Keep one description per company and repeat the same current text wherever that company appears in Master. Place it near company identity so the profile is easy to find.

Write a concise plain-language paragraph, normally 80–150 words or shorter when evidence is limited, covering the major known facts: trading name and registered legal entity, HQ, specialty and business segments, operating regions, project portfolio and scale, and sustainability intent or certifications. Include relevant size measures and distinguishing capabilities where evidenced. Explain the company in descriptive words rather than merely concatenating column labels. Preserve ALL CAPS for company names within the paragraph.

Distinguish projects found during research from the company's total portfolio: say “Research has identified 12 projects” unless a sourced company-wide total supports a stronger claim. Label company-reported counts and their dates. Describe sustainability commitments as stated intent and certification achievements only according to their verified status. When sustainability research has not begun, say it is pending; an absence of findings does not establish an absence of intent. Include only useful, material gaps rather than filling the paragraph with missing-value markers.

Generate the paragraph from sourced structured fields and linked project/sustainability records. Retain evidence links for the underlying claims and flag disputed or low-confidence claims explicitly, or omit them until resolved. Do not invent specialties, legal-registration status, project counts, size, or sustainability intent. Use the legal entity name when known without implying its registration was independently verified unless evidence supports that statement.

Refresh the description after every run that changes relevant company findings, including corrections and later-phase research, and record the update date. Retain earlier descriptions in the timestamped workbook snapshots. Preserve the date when the description remains unchanged. Phase 1 descriptions should grow into fuller profiles as Phases 3 and 4 add evidence.

Include the full description in the Dashboard search index so users can find companies through descriptive queries about their specialty, segments, regions, scale, projects, and sustainability activity. Keep structured fields available for precise filters; the narrative supplements them. Before delivery, confirm that descriptions agree with current underlying records, that repeated Master rows show the canonical text, and that a known phrase in a description returns the correct company in dashboard search.

## Workbook validation and delivery

- Use consistent Excel table styles, header filters, frozen panes, sensible number/date formats, text formatting for codes/phone numbers, clickable source links, and restrained confidence/status colors.
- Store confidence for each material field rather than replacing it with one overall company score. Keep long or multiple evidence records in Evidence, linked by record and field.
- Record phase status as `NOT STARTED`, `IN PROGRESS`, `BLOCKED`, or `COMPLETE`. Preserve phase gates despite partial exports.
- Recalculate formulas, check for formula errors and broken references, and inspect rendered Dashboard and Master layouts before delivery. Confirm all support sheets, rows, columns, links, and Excel table ranges are included in the export.
- Test combined company/function/region filters, a known term from a supporting sheet, a numerical size range, unknown-size records, reset behavior, and a no-match search. Confirm selected metrics and displayed counts agree with distinct IDs in the source sheets. Recheck when relevant data or controls change.
- Save the latest workbook and timestamped snapshot after validation and link the latest `.xlsx` at every handoff. After the Phase 1 completion gate, also link `apollo-contacts-upload.csv`. In Run Status, record Apollo export time, eligible/exported rows, rows with individual emails, review exclusions, and whether the export changed. Keep regional assignments and provenance in the workbook even though they are omitted from the minimal CSV. Summarize updates and any actual compatibility limitations.
