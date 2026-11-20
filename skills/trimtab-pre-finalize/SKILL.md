---
name: trimtab-pre-finalize
description: Prepare a Trimtab invoice for human approval without finalizing it. Use when a draft invoice is about to be finalized or sent, or someone asks whether an invoice is ready.
---

# Pre-finalize checklist

Read the draft and call `invoice.preview`. Before asking the person to approve `invoice.finalize`,
restate the invoice lines, subtotal, each tax line, total, and the number in `would_assign_number`.
Report identity snapshots, period, T&M and fixed-fee work, billable-cost lines, terms and due date,
incomplete weeks, late entries, and tax treatment. Week completeness is not readable via MCP because timesheets are not an exposed
resource. Derive an open extra from time-entry reads when `effective_kind=extra`; absorption records
are not exposed, so this is the observable signal. Confirm resolution with the user or by the
refusal from `timeEntry.absorb`, since an extra can be absorbed only once. Do not expect a
`warnings` field or invoice section labels from MCP; the `Fees`, `Sub-consultants`, and
`Disbursements` names belong to PDF rendering. Check the correction hint and QBO readiness where a
real read exposes it.

Before a firm's first invoice, read the `organization_settings` resource. If
`default_payment_terms_confirmed_at` is null, tell the owner Net 30 is the default and ask them to
confirm it or choose another term; an owner or admin records the answer with `orgSettings.set`.
That recorded timestamp, not invoice history, decides whether to ask again, so imported invoices do
not suppress the question and a failed finalize does not repeat it. Ask for a GST registration
number only when `invoice.preview` or `invoice.finalize` returns the missing GST registration number
refusal; an owner or admin records it with `org.update` using `gstRegistrationNumber` before
retrying. If the current draft has different terms, update it with `invoice.draftUpdate` using
`paymentTerms`.

This skill never finalizes, sends, voids, approves timesheets, or claims human approval. When the
person approves, call `invoice.finalize` once: the AI client shows its own approval prompt for the
tool (Allow once, Always allow, or Deny), and Trimtab runs the action on that call and records it
as approved through the client. Trimtab does not ask a second time. Report the receipt it returns:
the invoice number, the amounts and what reverses it. Preserve `isError` results and their registry
hints.
