# Change Order / CCO field guide

Derived from `cco-light.pdf`. Use this as the LLM's field checklist when a
person asks to make or prepare a Change Order / CCO. They do not need to ask
for a template.

## Form fields

- **Record:** record number, status, title, description / question / scope.
- **People and dates:** project phase, priority, assigned to, submitted by,
  sent to / party, date requested, date submitted / sent, due date, due date
  ASAP (Yes/No), date returned.
- **References and location:** specification section, drawing reference,
  discipline, address / cross-street, station start, station end.
- **Change Order value:** cost / net cost to project, billed percent (0–100),
  time impact (days), time extension (days).
- **Response:** response / review comments.
- **Supporting context:** use `shared-supporting-context.md` for the optional
  project/CMIS and supporting-file details on page two.

The PDF lists these Change Order status labels: Requested, Sent, Finalized,
Fully Billed, Combined, Rejected. They are static template labels, not a
substitute for the current HCH record contract.

## How to prepare an HCH Change Order

Use the field labels to gather only facts supplied by the person or their files.
Ask focused follow-up questions for missing required HCH information; do not
invent a CCO number, status, response, location, amount, billed percent, or
schedule impact. Keep unknown optional values blank. Dates use `YYYY-MM-DD`;
the form's boolean field uses Yes/No.

Before preparing an HCH draft, call `get_record_contract` and use the current
HCH CCO fields and accepted statuses as the authority. Keep external CMIS
transmittal details separate. Use the HCH draft preview and single signed-in
review; nothing is saved until the person checks the review and explicitly
confirms in HCH.

The blank Change Order PDF is context, not evidence. Never attach it as project
evidence. Actual photos and PDFs must be supplied separately and confirmed in
HCH's attachment review.
