# RFI field guide

Derived from `rfi-light.pdf`. Use this as the LLM's field checklist when a
person asks to make or prepare an RFI. They do not need to ask for a template.

## Form fields

- **Record:** record number, status, title, description / question / scope.
- **People and dates:** project phase, priority, assigned to, submitted by,
  sent to / party, date requested, date submitted / sent, due date, due date
  ASAP (Yes/No), date returned.
- **Response:** returned to sender (Yes/No), response / review comments.
- **References and location:** specification section, drawing reference,
  discipline, address / cross-street, station start, station end.
- **Cost and schedule:** cost / net cost to project, time impact (days), time
  extension (days).
- **Supporting context:** use `shared-supporting-context.md` for the optional
  project/CMIS and supporting-file details on page two.

The PDF lists these RFI status labels: Open, In Review, Approved, Rejected,
Closed. They are static template labels, not a substitute for the current HCH
record contract.

## How to prepare an HCH RFI

Use the field labels to gather only facts supplied by the person or their files.
Ask focused follow-up questions for missing required HCH information; do not
invent an RFI number, status, answer, location, cost, or schedule impact. Keep
unknown optional values blank. Dates use `YYYY-MM-DD`; the form's boolean
fields use Yes/No.

For a standalone RFI, create only the provider-native document and do not access
or save anything in HCH.

For an explicit request to create a new HCH RFI, call `get_record_contract` and
use its current fields and accepted statuses as the authority. Finish the draft
and content edits with the person in chat, then generate the final provider PDF
from those reviewed values. Pass the real PDF file reference to
`assistant_draft_review` with `requireChatFiles: true`; do not use this blank
reference PDF as the completed document or evidence. The existing HCH review
shows the final fields and file, lets the person choose the map location, and
requires explicit confirmation before saving. The HCH review does not update
the provider PDF, so if content must change there, cancel and regenerate the
document in chat first.

If the provider cannot expose an actual PDF file reference, stop before opening
the HCH review. Do not create an item-only RFI, generate a replacement PDF in
HCH, or switch to a device-picker upload. Explain that this provider cannot
complete the combined flow.

The blank RFI PDF is context, not evidence. Never attach it as the project photo
or supporting evidence. Actual photos and PDFs must be supplied separately and
confirmed in HCH's record review.
