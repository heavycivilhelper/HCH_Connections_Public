# Bundled record-form references

These guides are extracted from the existing neutral, fillable PDFs. The
Markdown is the portable LLM instruction context; the PDFs remain beside it as
visual source references:

| Record type | LLM field guide | Source PDF |
| --- | --- | --- |
| RFI | `rfi.md` | `rfi-light.pdf` |
| Directive | `directive.md` | `directive-light.pdf` |
| Submittal | `submittal.md` | `submittal-light.pdf` |
| Change Order / CCO | `cco.md` | `cco-light.pdf` |
| Attachment | `attachment.md` | `attachment-light.pdf` |
| Shared second page | `shared-supporting-context.md` | Repeated in each PDF |

Keep this directory in the shared skill source and sync it into every provider
package. Do not maintain provider-specific copies by hand. The guides are not
served from the HCH web app, are not MCP resources, and are not uploaded to
records. Their fields are context only; `get_record_contract` is authoritative
for current HCH fields and statuses. Page-two project/CMIS details remain
separate from HCH fields, and actual evidence files remain separate.
