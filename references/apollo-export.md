# Apollo contact CSV export

The user supplied an Apollo contact-upload template and requested a minimal contact export alongside the full Excel master. Generate a file for user upload; uploading to Apollo and paid enrichment require separate instructions.

## Template and permitted fields

Use [../assets/apollo-contacts-template.csv](../assets/apollo-contacts-template.csv). The supplied template had these eight headers in this order:

`First Name,Last Name,Title,Company Name,Email,Phone,Stage,Person Linkedin Url`

It did not contain a company-domain field. Append `Company Domain` as the ninth header to satisfy the user's explicit domain requirement. Retain the original eight headers and their order. During an actual upload, map the added column to Apollo's available company website/domain field rather than assuming automatic recognition. If the user supplies a revised template later, reconcile this mapping to that template before exporting.

| CSV column | Population rule |
| --- | --- |
| First Name | Person's evidenced first/given name. |
| Last Name | Person's evidenced last/family name where known. |
| Title | Blank by default. |
| Company Name | Canonical company name in ALL CAPS. |
| Email | Attributable individual business email if available and suitable for export; otherwise blank. |
| Phone | Blank by default. |
| Stage | Blank by default. |
| Person Linkedin Url | Blank by default. |
| Company Domain | Verified official company website hostname, such as `example.com`. |

The template's sample rows illustrate formatting only. Export researched contacts, not the example people or their details. Keep all richer fields, including titles, phone numbers, LinkedIn profiles, company codes, regional scope, confidence, and evidence, in the Excel workbook.

## Export timing and eligibility

1. Complete Phase 1 across the scoped list and pass its completion gate before creating the first upload CSV. This is a Phase 1 handoff artifact and does not start Phase 2 enrichment early.
2. Include each identified ICP contact with an evidenced name, resolved company association, and official company domain. A person whose precise region is unknown may still be included when their identity and employer are resolved; retain that limitation in the workbook.
3. Include contacts without email so the user can enrich them in Apollo. Leave Email empty. Do not substitute company mailboxes, guessed patterns, `NOT FOUND`, `N/A`, or other placeholders into any upload field.
4. Hold uncertain person/company matches, unresolved domains, and conflicting individual-email ownership in the workbook Review sheet rather than presenting them as import-ready. Record each exclusion and the reason. A temporary company tracking reference or unassigned permanent code alone does not block export if employer identity and domain are resolved; company codes are not CSV fields.
5. Update the cumulative CSV after every subsequent run. Preserve a timestamped snapshot with the workbook checkpoint and record row counts in Run Status. When no contacts qualify, provide a header-only CSV and explain the exclusions.

## Name, domain, and email handling

- Preserve evidenced name spelling and initials, removing honorifics such as Mr./Ms./Dr. from name fields. Use explicitly identified given/family names where available. When only a full name is known and its components are ambiguous, place the full name in First Name and leave Last Name blank; record the limitation in the workbook rather than inventing a family name.
- Parse the official website as a URL. Export its hostname without scheme, path, query, fragment, port, trailing slash, or a leading `www.`. Normalize hostname casing. Preserve meaningful subdomains and country-code suffixes; do not reduce `example.co.in` to `co.in` or infer the company domain from a contact email.
- Email must belong to the named professional at the researched employer. Shared inboxes such as sales, info, enquiry, marketing, investor relations, or switchboards belong in company-route fields in the workbook and must never populate the person's Email column. A source explicitly listing an email as a company route remains a company route even if its local part resembles a person's name.
- An attributable published individual business email may be exported, retaining its published/unverified status in the workbook. Record provider verification status separately. Keep inferred, masked, conflicting, known-invalid, or historical-employer addresses out of the CSV. Never label an email technically verified solely because it was found online.
- Populate the five permitted columns only by default, even when other details are available. Later explicit user requests may add supported optional fields.

## Deduplication and validation

- Export one row per person per company, regardless of how many regional or functional assignments the person has. Keep distinct people who share a name when evidence establishes separate identities. Company-domain sharing across legal entities does not justify merging contacts automatically.
- Check collisions using the stable contact/company IDs in the workbook and, where available, attributable individual emails. Retain the internal mapping in the workbook without adding unrequested CSV columns.
- Use UTF-8 CSV with a header row and standard quoting for commas, quotation marks, and line breaks. Use a CSV writer and parse the saved file back to check its structure.
- Validate the exact nine headers, uniform field count, nonblank name/company/domain for exported rows, blank unused columns, hostname-only domains, email syntax where populated, and no shared/company-route email values. Reconcile eligible, exported, deduplicated, excluded, and email-populated counts to the current workbook.
- Link the saved CSV alongside the Excel workbook at each applicable handoff. Report whether it contains new or changed rows. Never claim an Apollo import or enrichment succeeded merely because this file was generated.
