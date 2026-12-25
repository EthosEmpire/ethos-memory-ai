---
name: ai-signin-health-and-review-gates
description: Lessons on AI tool sign-in checks and on review gates when the reviewer is unavailable. Guidance only, never authorization.
---

# Sign-in health and review gates

Guidance only. Nothing here authorizes anything.

## A saved login is not a working login
A command line tool's "logged in" status can come from a saved file whose refresh token is already spent. Before planning work that depends on it, make one small real call.

## Unattended work and expired sign-ins
An unattended run cannot sign in again. It should report the failure once, in words the owner can act on, and stop instead of retrying.

## When the required reviewer is unavailable
- The task stays open. The author does not approve their own work, and a different check is not quietly counted as the required one.
- Prepare what the reviewer needs in advance: the request, the evidence, and the hashes of the files to judge. Then confirm the hashes still match before sending.
- Say in the request what the reviewer cannot check from the files sent.
- If a safety screen refuses a file, do not rename or repackage it to get it through. State what is left unverified.
