---
name: trimtab-refusals
description: Recover safely from Trimtab MCP refusal results and registry hints. Use when a Trimtab tool returns isError true or a refusal.
---

# Refusal etiquette

Treat `isError: true` as a normal tool result. Read its text and `_meta.registryHints`, stop the
refused operation, and correct only what the schema and hint make unambiguous. Missing authority,
identity, amount, or intent requires one focused user question. When `resolveOrgId` refuses
because more than one organization is visible, call
`organization.discover` and ask which organization by its returned name (for example, “Example Studio or
the other firm?”). Never ask the person for an organization ID. After the person chooses, pass that
organization's discovered `id` as `orgId` on the retry. Never probe another org, retry a refused
money verb unchanged, pass a confirmation argument, or replace a refusal with success.
A `duplicate_call` refusal means that operationId already ran under this tool: read the record to see
whether the earlier call went through, and tell the person. A separate action takes a new operationId.
An `operation_id_missing` refusal means the call named no operation: send a new UUID as `operationId`.
Refusals for unknown verbs or resources do not guess a near-match and direct the person to the registered list.
