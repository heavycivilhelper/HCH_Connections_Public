# Lookups and Heavy

For a saved record use `get_record_context(projectId, recordType, recordNumber)` with the displayed number (3 can match 003). Check project, type and number on no match. Ask which title or number on ambiguity. Report exact saved status, labels and address. Never reverse-engineer intersections from coordinates or infer attachment state from this lookup. Use `get_record_contract` for supported types, labels and exact status choices by projectType.

For a project question, disclose that HCH keeps the question and answer in provider-labeled Heavy history. Send only the relevant question via `ask_heavy` with a fresh requestId. Reuse it only for an identical retry. Until complete, call `get_heavy_answer_page` with returned projectId, requestId, snapshotId and cursor=nextCursor. Keep order, counts, source context and all requested items. On missing/repeated cursor, expiry or changed snapshot, report incomplete results. Never mix snapshots or repeat the question for pagination.

## Explicit status change

Only with `records:status`, an available `change_record_status` and an unambiguous user request, resolve the record as above and check the live contract. Never substitute a different status, approve work, bill, combine records or alter other fields. Direct other edits to the HCH editor.

Call `change_record_status` directly with projectId, recordType, recordNumber, valid status, expectedVersion from the exact lookup's version and fresh UUID requestId. No second HCH review. Only savedToHch=true confirms success. changed=false means already at that status. Retry uncertainty with identical arguments and requestId. On stale version, re-read and resolve conflicts before proceeding. For “close and attach”, process the status first, then the separate file review. Cancellation or failure of that review does not undo a closure.

For a requested project briefing, these exact ask_heavy questions use structured records without HCH model charges. Use “Show priority deadlines”, “Show recent record changes” or “Review directive follow-ups”. Preserve the 20 item limit and distinguish flagged directives from financial exposure. Missing links alone do not justify claims.
