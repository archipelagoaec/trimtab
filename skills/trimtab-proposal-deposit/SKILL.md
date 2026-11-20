---
name: trimtab-proposal-deposit
description: Guide the proposal to accepted deposit flow using Trimtab verbs. Use when someone prepares, finalizes, sends or records acceptance of a proposal, or asks about its deposit.
---

# Proposal to deposit

Read the project, company, proposal, roles, item fees, proposed hours, validity, and deposit policy
with `organization.discover` and generated `proposals.list/show` tools. Use the corresponding
`proposal.*` verbs for edits, read the returned proposal and invoice draft, and require human
direction for finalize, send, and accept. Use `proposal.read` to restate the items, fees and total
before the person approves `proposal.finalize` or `proposal.send`; the AI client then asks for
approval of the call itself, and Trimtab does not ask again. `proposal.accept` is the transition that graduates the
project and may issue a deposit according to the effective setting **and the caller's effective
`invoice.finalize` authority**. If a member lacks that authority, acceptance is still recorded and
the deposit remains a draft for an approver, with the pending disposition explained to the person.
Proposed hours become estimated hours only through acceptance. Never edit history or imitate
acceptance with an invoice write.

`proposal.accept` takes a sent proposal. When the client already agreed outside Trimtab (signed
elsewhere, by email, verbally, or the work is already under way), do not send the proposal to them:
use `proposal.recordAccepted` on the finalized proposal with who agreed, how, the date they agreed
and any evidence. It marks the proposal sent and accepted with no email, then does everything
`proposal.accept` does. A draft must be finalized first. For work already under way that should
not raise a deposit invoice, set `proposal.setIssueDepositOverride` to false before recording it.
