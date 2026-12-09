# Attachment field guide

Derived from `attachment-light.pdf`. Use this as the LLM's field checklist when
a person asks to create an Attachment record. They do not need to ask for a
template.

## Form fields

- **Record:** record number, status, title, description / question / scope.
- **Evidence context:** address / cross-street.
- **Supporting context:** use `shared-supporting-context.md` for the optional
  project/CMIS and supporting-file details on page two.

The PDF lists these Attachment status labels: Draft, Captured, Processing,
Uploaded, Reviewed, Failed, Archived. They are static template labels, not a
substitute for the current HCH record contract.

## How to prepare an HCH Attachment record

Use the field labels to gather only facts supplied by the person or their files.
Ask focused follow-up questions for missing required HCH information. Keep
unknown optional values blank. Dates use `YYYY-MM-DD`; boolean values use Yes/No.
Before preparing an HCH draft, call `get_record_contract` and use the current
HCH Attachment fields and accepted statuses as the authority.

The blank form is context, not evidence. It describes a supporting file; it
does not contain or upload that file. Keep actual photos and PDFs separate,
associate them with the correct HCH record through the attachment review, and
require the person to explicitly confirm in HCH. External CMIS transmittal
details stay separate from HCH fields.
