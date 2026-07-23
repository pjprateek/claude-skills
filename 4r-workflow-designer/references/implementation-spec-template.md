# Implementation Spec — Template

Use this structure when Step 9 offers an implementation-ready file, after the workflow brief has already been saved. This file is for someone to actually go and build the thing — concrete tool configuration, not categories.

---

# [Workflow name] — Implementation Spec

**Companion to:** `workflow-<short-name>.md`
**Date:** YYYY-MM-DD

## Prerequisites

- Accounts/logins needed (e.g. Zapier account on X plan, WhatsApp Business API access, Google Workspace)
- Access/permissions to arrange beforehand
- Any existing data that needs to be exported/cleaned before setup starts

## Step-by-step configuration

For each tool in the solution, in build order:

### [Tool name]
1. …
2. …
(Concrete steps: which trigger, which fields map to which, what the exact condition/filter is, what the output template looks like — not "connect the tools", but the actual clicks/settings.)

## Test checklist

- [ ] Test with one real (or realistic sample) input end-to-end
- [ ] Confirm the human review/approval point actually fires where expected
- [ ] Confirm failure case: what happens if a required field is missing/malformed
- [ ] Confirm the record of truth (from the 4R Record analysis) gets updated correctly

## Rollback / undo notes

- How to pause or disable the automation if something goes wrong
- What manual process to fall back to in the meantime
- Who to notify if it breaks
