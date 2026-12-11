---
name: bk-setup
description: Connect or troubleshoot Banyan Knowledge Lite, discover its current Knowledge and Memory tools, and explain consent and Default routing. Use for BK setup or missing tools, not general Agent configuration.
---

# Set up Banyan Knowledge Lite

BK provides governed Knowledge Claims and, when enabled, dynamic Memory notes.
Claims retain trust and lifecycle evidence; a Memory note is daily context, not
a confirmed Claim. Neither feature authorizes automatic conversation capture.

## Connection and capability checks

- Inspect the actual enabled BK connection, advertised tool descriptions and
  input schemas. An installed skill, manifest or cached grant proves neither a
  working connection nor current authority. Use host-namespaced tool names as
  advertised; prefer canonical v2 when available.
- In v2, governed Knowledge uses `knowledge.claims.list`,
  `knowledge.claims.get`, `knowledge.claims.search`, `knowledge.claims.capture`,
  `knowledge.proposals.create`, `knowledge.proposals.list`,
  `knowledge.proposals.get`, and `knowledge.claims.transition.prepare` /
  `knowledge.claims.transition.commit`. Optional dynamic Memory uses
  `memory.list`, `memory.get`, `memory.search`, `memory.capture`, and
  `memory.remove`. These are different records and workflows.
- Legacy v1 can instead advertise `memory.create`, `memory.list`, `memory.get`,
  `memory.search`, `proposal.create`, and `memory.transition.prepare` /
  `memory.transition.commit` for Knowledge. Use these only when the current
  catalog actually advertises their Knowledge contracts. The name `memory.*`
  alone does not identify a record type; never interpret a v2 Memory note as a
  legacy Knowledge Claim or call a guessed alias.
- The distributed connection targets the InnoLotus OLS01 installation. Establish
  that this is the user's intended BK before connecting or sending content.
  For another installation, use its operator-supplied MCP URL and the
  repository's configuration/export procedure. Do not edit installed caches or
  fall back to a public instance. A skills-only pack can use an existing BK MCP
  connection without adding a duplicate connection.
- Remote OAuth uses BK's web login and consent, not a third-party social account
  or bootstrap/recovery administrator. Never request a password, token, recovery
  secret or API key in chat. Let the host run its login flow. The user can select
  the capabilities offered by the current consent screen; read entry does not
  imply consent to writes. Existing tokens need fresh consent to gain selected
  capabilities; refreshing an old grant cannot add them.
- Historical OAuth scope names remain: `bk.memory.read` for Knowledge reads,
  `bk.memory.write` for Claim capture, `bk.memory.propose` for proposals,
  `bk.memory.govern` for lifecycle changes, and `bk.project.write` for Project
  creation. Dynamic Memory has separate transport scopes `bk.memory-zone.read`,
  `bk.memory-zone.capture`, and `bk.memory-zone.remove`. Request only the
  capabilities needed and offered by the installation/client. `offline_access`
  enables refresh, not extra authority. Local MCP retains its read-only ceiling.
- Shared Knowledge and Memory use one Agent–Project grant: Read covers both
  reads, Write covers Claim capture and Memory capture, Govern covers Claim
  transitions and Memory removal. Transport scopes, enrollment and host approvals
  still apply. When Project permission enforcement is OFF, shared Project ACLs
  are bypassed and grant editing is unavailable; private isolation and the
  transport ceiling remain. Do not create a second independent Memory grant or
  bypass host approvals to repair a missing capability.
- New-Agent consent provisions its private Memory space within Default and, when
  Project enforcement is ON, the selected Default Knowledge access. Binding an
  existing Agent does not silently expand its Project grants. Clients bound to
  the same Agent share that Agent's private Memory library; a different client
  connection is not automatically a separate private identity.

## Route without a Project-selection prompt

1. Respect a Project explicitly selected by the user for this task. Validate its
   exact ID with advertised `project.get`, or resolve an operator-supplied exact
   namespace/key with `project.resolve`. Do not infer bindings from repository
   names, paths, URLs, customers or fuzzy labels.
2. If no Project is specified, omit `projectId` on canonical Knowledge calls so
   the server selects Default. On dynamic Memory calls, omit it for the enrolled
   Agent's private namespace within Default. Do not ask the user to choose a
   Project or create one just to start ordinary capture or recall. Omission is
   different from sending null or an empty value.
3. Supplying a Project on dynamic Memory calls selects shared Memory, including
   when that ID is Default. Preserve private omission on subsequent calls and
   retries; a returned Default Project ID is not permission to switch to shared
   Memory. No owner or Agent selector is accepted from user tool arguments.
4. For advertised legacy schemas that require a Project, resolve the built-in
   Default using the installation's `project.get` (stable Default ID
   `8fe1d7e1-1c42-4b7e-9f21-5274f57d44a0`) and use the verified result. If Default
   or the required capability is unavailable, report that limitation. An invalid,
   missing or forbidden explicit Project must never fall back to Default,
   private Memory, another Project or another installation.
5. Use `project.list` when the user requests Project browsing or selection. A
   missing Project does not authorize `project.create`. Creation requires an
   explicit request and an advertised tool; after an indeterminate result,
   inspect and reconcile before retrying this non-idempotent action.

Report the installation, effective Default/private or explicit shared routing,
and task-relevant capabilities. Distinguish disabled endpoint, transport failure,
login required, missing consent and unavailable Project from empty results.
No model installation is required for ordinary capture or baseline retrieval.
