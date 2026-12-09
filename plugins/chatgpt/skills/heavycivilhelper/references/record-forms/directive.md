# Directive field guide

Derived from `directive-light.pdf`. Use this as the LLM's field checklist when
a person asks to make or prepare a Directive. They do not need to ask for a
template.

## Form fields

- **Record:** record number, status, title, description / question / scope.
- **People and dates:** project phase, priority, assigned to, submitted by,
  sent to / party, date requested, date submitted / sent, due date, date
  returned, due date ASAP (Yes/No).
- **Response:** response / review comments.
- **References and location:** specification section, drawing reference,
  discipline, address / cross-street, station start, station end.
- **Cost and schedule:** cost / net cost to project, time impact (days), time
  extension (days).
- **Supporting context:** use `shared-supporting-context.md` for the optional
  project/CMIS and supporting-file details on page two.

The PDF lists these Directive status labels: Pending, In Review, Approved,
Combined, Rejected, Closed. They are static template labels, not a substitute
for the current HCH record contract.

## How to prepare an HCH Directive

Use the field labels to gather only facts supplied by the person or their files.
Ask focused follow-up questions for missing required HCH information; do not
invent a Directive number, status, response, location, cost, or schedule impact.
Keep unknown optional values blank. Dates use `YYYY-MM-DD`; the form's boolean
field uses Yes/No.

Before preparing an HCH draft, call `get_record_contract` and use the current
HCH Directive fields and accepted statuses as the authority. Keep any external
CMIS transmittal details separate. Use the HCH draft preview and single signed-in
review; nothing is saved until the person checks the review and explicitly
confirms in HCH.

The blank Directive PDF is context, not evidence. Never attach it as project
evidence. Actual photos and PDFs must be supplied separately and confirmed in
HCH's attachment review.
