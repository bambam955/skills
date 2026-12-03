---
name: periodic-project-review
description: Runs a review of recent changes to a project. Used in scheduled review threads.
license: MIT
metadata:
  author: MRX Technology, Inc.
  version: "0.1.0"
  source: https://gitlab.com/mrs-electronics/dx/agent-skills
---

# Periodic Project Review

Review the changes that occurred on the default branch of this project in the past few days.

Focus on the following areas:

- security vulnerabilities
- code complexity
- out-of-sync docs

For each discovered concern (max of 3 per session):

1. Determine a better way to implement the code.
2. Create a low-mode thread to implement and verify the fix, commit and push a fix branch, and open a draft MR using the proposed approach.
3. Report each finding with its draft MR link and verification result.

## Authorization

- A request to run this skill authorizes the fix workflow above; do not ask again for approval to implement fixes or create draft MRs.
- Pass this authorization to each fix thread, including for firmware-update and device-communication fixes that repository guidance otherwise requires approval to change.
- Keep fixes scoped to the reviewed concerns and follow the repository's validation and MR conventions.
- This authorization does not include merging MRs, deploying, applying migrations to shared databases, changing live infrastructure, or testing changes against real hardware; obtain separate approval for those actions.
