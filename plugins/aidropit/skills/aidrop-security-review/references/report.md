# Writing the report

## What to include

Include issues that could cause serious harm:

- **Critical:** a realistic path to widespread harm, such as control of the application or its servers, many accounts or customers' private data, large financial loss, or destruction of important data.
- **High:** serious harm that is smaller in scope or needs particular conditions. Examples are access to another person's account or private data, meaningful unauthorised changes, a usable path to a protected secret, or a long outage that someone can cause.

Judge the harm and how realistically it can happen, not the type of flaw. One affected customer, or an attacker who must sign in first, can still mean a serious issue. Leave out style, general hardening advice and small flaws unless together they make a serious path. Include every serious issue that you confirm.

## Summary

Start with the facts:

- **Result:** use the first line that fits:
  1. `Serious issues found (<number>)`, adding `; review incomplete` if any relevant area was not finished.
  2. `Review incomplete` if you confirmed no serious issues but a relevant area was not finished, or an open question could change the result.
  3. `No serious issues found in the reviewed scope` if you finished everything relevant.
- **Target:** mode, commit IDs, and whether the code was staged or uncommitted. If you had no commit ID, say so.
- **Instructions:** the aidrop-security-review skill, and the guides you used.
- **Reviewed:** the main areas you read and followed.
- **Not reviewed:** missing files, skipped areas and why, unchecked dependency advisories, Git history, and live settings. Say which of these were outside the request and which make the review incomplete. If dependencies are relevant, unchecked advisories make it incomplete. Git history and live settings are outside the request unless the user included them or a possible serious issue depends on them.

Never turn "no serious issues found" into "secure", "safe" or "approved". If you could not review anything, say that and give no result about the code.

## Issues

List the worst issue first, using this layout:

> **1. High: Any customer can download another customer's invoices**
> - **Where:** `src/invoices/download.ts:48`
> - **How it happens:** who starts it, what they control, and the steps that lead to harm.
> - **Why nothing stops it:** the safeguard that is missing or avoided, with its location. In `changes` mode, add what the change made possible.
> - **Harm:** what is affected, how widely, and what conditions must be true.
> - **Fix:** the specific change and where to make it. If a secret or data may already be exposed, add the immediate action, such as replacing the credential.
> - **How to check the fix:** the unsafe case and the result it should now give. Do not run it as part of this review.

This example only shows the layout. Use file and line references that you have read. If you only know the file, leave out the line.

## Open questions

For each question, give the location, the missing fact, how it could change the result, and who or what could answer it. Keep unproven claims here, not under issues. Leave this section out if it is empty.

## Already present

In `changes` mode, list any separate, severe flaws that you happened to notice. Use the issue layout, and say that the change did not cause them. Do not include them in the result's issue count, but tell the user about them clearly. Leave this section out if it is empty.

Finish there. Do not fix anything, open tickets or contact anyone unless the user asks.
