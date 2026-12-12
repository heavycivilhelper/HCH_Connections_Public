# Evidence in HCH

A file made in chat is not automatically in HCH. RFIs and custom pins can be reviewed without attachments. Leave evidence out unless requested. Never infer capture time or GPS. Do not use a bundled blank form as evidence.

For a new item use assistant_draft_review as described in review.md. To append evidence to a saved target, use assistant_attachment_review with projectId and target {kind: "record", type, number} from an exact lookup or {kind: "pin", title} for a unique exact pin. Clarify ambiguity. Preserve fields, locations and existing evidence.

Verify files and destination in the signed-in review. Use its secure fallback link if embedding fails. Only report saved files after confirmation. Report individual upload outcomes. Retry only missing files in the same review. Never repeat creation or a status change. For manual uploads use https://heavycivilhelper.com/app/web/records/attachments.

## Claude device selection

Claude cannot send files from this chat to HCH. For a record or pin without evidence, open the review directly. For requested device evidence, let the user select a JPG, PNG, WebP or PDF in HCH. PDFs are valid evidence for every supported HCH record type.

If asked to transfer a chat file, explain the limitation and ask whether the user wants to select it from their device. A standalone document can be saved locally first. Never claim a transfer from chat or generate a document just to place a record on the map.
