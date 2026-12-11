---
name: bk-capture
description: Capture user-authorized daily Memory notes, governed Knowledge Claims or source-backed untrusted proposals in Banyan Knowledge Lite. Reading or discussing information alone does not authorize a write.
---

# Capture in BK

Use the user's intended installation and the current advertised tool schemas.
Prefer canonical v2. Respect an explicit Project; otherwise omit `projectId` so
Knowledge uses Default and dynamic Memory uses the enrolled Agent's private
Default namespace. Do not ask for Project selection. Explicit shared Default
Memory is different from private Memory: keep omission with the payload and all
retries, even when results contain Default's Project ID. Invalid, missing or
forbidden explicit Projects must never fall back to another scope or instance.
Use legacy tools only when the current catalog advertises their Knowledge
contracts; resolve a required legacy Default as described in `bk-setup`.

## Choose the requested record type

- For daily context, preferences or observations the user asks to retain as
  Memory, use advertised v2 `memory.capture`. Send the selected text as `body`,
  one UUID `operationId` and `userConfirmed=true` only when the user actually
  authorized that exact note capture. This is a dynamic note, not a trusted
  Claim, source-backed proposal or automatic promotion into Knowledge.
- For knowledge the user explicitly asks BK to retain as a governed Claim, use
  `knowledge.claims.capture`. Its legacy equivalent is `memory.create` only
  when that Knowledge contract is actually advertised. Retain a genuine source
  locator, the user's confirmation of the assertion, or both. A source is not
  mandatory for the user's own experience, decision or procedure.
- For Claim capture, set `userConfirmed=true` only when the user has affirmed
  the assertion being stored. An explicit "remember this: ..." supplying the
  user's own fact can provide confirmation; "import/summarize this page" or
  approval of a tool call does not confirm every extracted assertion. Never
  manufacture confirmation, sources, signatures or citations.
- Use `knowledge.proposals.create` (advertised legacy `proposal.create`) for a
  user-authorized source-backed untrusted candidate awaiting administrator
  review. It requires a genuine `sourceLocator` and does not create a reviewed
  Claim. If the evidence required for the requested Claim/proposal is missing,
  keep a draft and ask for that evidence; do not switch to a different record
  type merely to bypass validation or review. Proposal acceptance/rejection
  belongs to the administrator workflow; do not invent a review tool.

Infer daily Memory versus governed Knowledge from the user's stated intent and
context. Clarify that intent only if it remains materially ambiguous; an omitted
Project never requires a Project question. A skill grants no capability and does
not authorize storage just because content was discussed or retrieved.

## Shape and submit

1. Preserve the user's language, conditions and uncertainty. Split independent
   assertions only within the requested scope. Obtain authorization for a
   substantial inferred rewrite or unapproved bulk import.
2. For Claims/proposals, choose the real category: `Fact`, `Experience`,
   `Decision`, `Procedure`, `Note` or `Reference`. `memoryArea` is an optional
   label, not a security boundary. Follow schema limits for assertion, content
   and source locators. Dynamic Memory accepts a note body, without inventing
   Claim categories or trust metadata. Never store credentials, recovery material
   or unrelated personal data.
3. When appropriate and permitted, look for a duplicate in the same record type
   and scope. Changes to an existing Claim need the separately authorized
   lifecycle workflow; duplicate insertion does not correct it. Project creation
   also requires its own request and advertised capability.
4. Preserve the complete payload, record type, connection and scope choice with
   its retry identity. Claims/proposals use one UUID `idempotencyKey`; dynamic
   Memory uses one UUID `operationId`. An exact retry after an uncertain response
   reuses that key and identical intent. Changed content, category, trust evidence
   or private/shared/Project scope is not an exact retry. Do not retry with a new
   key to evade a conflict, resurrect a removed note or force success.
5. Report only the actual result: Claim, proposal or Memory ID, effective scope
   and whether the item is a governed Claim, pending untrusted proposal or
   dynamic note. A returned Project ID does not make private Memory shared. If
   the write outcome is unknown, say so and reconcile through the supported
   exact retry path; do not invent completion or an ID.

Ordinary Agent capture requires no generation service or embedding. Respect host
approvals and transport ceilings; missing capabilities need the normal consent
route, not a broader substitute or an admin/API bypass. Do not silently capture
conversation turns or fetched content. Do not add repetitive confirmation when
the user already clearly authorized the exact capture and supplied its required
trust evidence.
