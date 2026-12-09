# HeavyCivilHelper for Claude

This marketplace plugin bundles HeavyCivilHelper's Claude workflow skill and
record-form guides. Its `.mcp.json` points to the live production MCP endpoint
at `https://heavycivilhelper.com/api/assistant/mcp`. Claude prompts each person
to authorize HCH through OAuth; no account credentials are included.

The HCH Privacy Policy is at https://heavycivilhelper.com/privacy. HCH service
use remains subject to the Terms of Service at https://heavycivilhelper.com/terms.
The plugin source has a separate proprietary license in `LICENSE`.

Five provider-neutral Markdown field guides, derived from the existing fillable
PDFs, are bundled under `skills/heavycivilhelper/references/record-forms/`.
The source PDFs are included as visual references. Neither guides nor PDFs are
exposed in the HCH web app, served as MCP resources, or automatically uploaded
to a record. The plugin installs the Claude skill and configures the HCH
production connector together.

Refreshing a manually configured MCP connector does not install or load skill
files. This plugin bundles the skill with its connector configuration. HCH has
no PDF-generation tool; standalone document output depends on Claude's
file-generation capability.

## Try the plugin

After installing the plugin and completing HCH OAuth, try the standalone
document request first:

> Make an RFI from these notes: [what happened, where, and what needs an answer].

You do not need to say “template.” The plugin should use its bundled RFI field
guide automatically and draft a standalone document. This request should not
call HCH tools or upload anything. If Claude cannot generate a file in the
current surface, it should return the completed text and say no PDF was
generated.

To create an item-only HCH RFI, say:

> Create an item-only RFI in HCH in [project] from these notes: [details]. Use the bundled guide, then open the existing HCH review so I can choose the location and confirm.

For a new RFI or other record with a photo from your device, say:

> Create an RFI in HCH in [project] from these notes: [details]. Open the existing review without a chat attachment so I can select a JPG from my device, choose the location, and confirm.

The existing signed-in HCH review handles all three paths: item only; item plus
a device-selected JPG/PNG/WebP; or an RFI with the final provider-generated PDF.
Only the provider-PDF-backed RFI route requires the actual provider PDF. In the
MCP call, Claude marks that route with `requireProviderPdf: true`. The HCH
device picker cannot replace the provider PDF for that selected route.

Anthropic currently documents that remote custom connectors cannot use its file
transfer feature. Therefore, a Claude chat PDF or image is not automatically
available to HCH. When a file was requested but not transferred, Claude should
ask before preparing a review for the person to select the file from their
device. Do not invent `download_url` or `file_id` values. Keep the actual
provider-file route blocked unless a supported real file reference arrives.

## Separate workflows and limits

- **Make an RFI:** Uses the bundled guide for standalone document drafting. It
  does not access HCH, create a record, or upload anything. A finished file can
  be saved without HCH, or attached later if the user separately asks.
- **Create an HCH record:** Uses the live record contract and existing HCH
  review. The new record can be item-only or use a device-selected file. PDFs
  are valid evidence for every supported record type, not just RFIs.
- **Create an HCH RFI with its provider PDF:** Requires the final provider PDF
  as a real file reference and `requireProviderPdf: true`. The current Claude
  remote custom connector cannot transfer that file, so this route is
  unavailable until the connector supports the transfer. Do not silently
  replace it with a device-selected PDF.
- **Draft another standalone record document:** Uses the matching Directive,
  Submittal, CCO, or Attachment guide without accessing HCH.
- **Add evidence to an existing record or pin:** Uses the existing attachment
  review for an exact destination. It appends only the selected file after
  confirmation; it does not edit saved fields or location.
- **Close a directive and attach a field photo:** Changes the requested valid
  status directly, then opens a separate attachment review. Since Claude's
  remote connector cannot transfer chat files, ask before letting the person
  choose the photo from their device. Report the status and attachment results
  separately; the attachment still needs HCH confirmation.
- **Create a new pin:** The existing Add Pin review remains available as a
  separate action. This change does not create a new map workflow.

The HCH service supports authorized project access, Heavy questions, read-only
record lookup, explicitly requested status changes when the connection grants
`records:status`, and completeness checks for unsaved addition drafts. Status
changes affect saved project data and history; they do not edit other fields or
evidence. A check can
identify missing fields and review warnings; it is not authorization, approval,
or a save. For a new record, custom pin, or category, the assistant opens one
signed-in HCH review. The user can complete or change the unsaved addition,
check any applicable map placement or attachments, and explicitly confirm it
there. Assistant tools do not save these additions. The status tool only
changes the requested valid status; other saved fields still require HCH's
normal record editor. A general field issue must first be classified as a
supported HCH record or custom pin; HCH has no issue record type. Direct
transfer of chat-hosted files is not available with Claude remote custom
connectors according to Anthropic's current guidance. Item-only creation and
device-selected image/PDF paths remain available through the signed-in HCH
review. A provider-PDF-backed RFI remains unavailable unless Claude supplies a
real file reference; do not silently fall back to a device-selected PDF for
that route. Route saving remains outside this workflow.

The bundled blank forms are LLM context, not evidence files. Existing Add Pin
and existing-record attachment workflows remain distinct.

The package contains no account credentials or tokens. Its public production
endpoint is configured in `.mcp.json`; each person completes HCH OAuth before
Claude can access authorized project information. Review the consent and
privacy information before enabling the connector.
