---
name: trimtab-log-a-week
description: Guide a complete weekly time-logging workflow in Trimtab over MCP. Use when someone logs, dictates or reviews a week of hours, or submits or approves a timesheet.
---

# Log a week

Confirm project, item or task, and date range before writing. When exactly one organization is
visible, omit `orgId` and let Trimtab resolve it. When several are visible, call
`organization.discover` and ask which organization by name; carry its discovered ID in the tool
call. Never ask the person for an organization ID. Read the target structure first and never guess
a record UUID. Use `timeEntry.create` with integer minutes and the user's facts, and a new
`operationId` for each entry (two identical entries are two operations; resend the same one only
when retrying that entry);
choose `normal`, `extra` with `kindReason`, or `non_billable` rather than silently classifying.
`timer.start`, `timer.stop` and `timer.cancel` each take a new `operationId` too, and the same one
only when retrying that click.

Read `time_entries` after each batch using `entry_date` and returned fields such as `minutes`,
`kind`, `effective_kind`, `item_in_fee`, and `note`. Derive an open extra when
`effective_kind=extra`; absorption records are not exposed, so this is the observable signal. Do
not expect a `warnings` field from MCP. Confirm resolution with the user or by the refusal from
`timeEntry.absorb`, since an extra can be absorbed only once. Surface cap and completeness facts
only when a real read returns them. Calendar suggestions are optional evidence and require user
direction before acceptance.
Use `timeEntry.move` for filing, `timeEntry.rekind` only for an authorised change to another
person's kind, and `timesheet.submit` only when the user explicitly asks to submit.
When explaining flagged entries, say that entries need attention when the item is not in the fee.
Approval acts then tells: `timesheet.approve` and `timesheet.approveMany` run when called, and
`timesheet.reopen` with a reason undoes an approval. Approve only weeks the person asked for. Report
which weeks were approved and which were skipped, with the flagged count, and read `time_entries`
for hours rather than inventing totals.

For dictation, turn the user's notes into proposed entries, confirm ambiguous project, item, date,
minutes, and kind choices, then submit the same typed `timeEntry.create` calls.
