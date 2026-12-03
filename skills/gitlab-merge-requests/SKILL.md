---
name: gitlab-merge-requests
description: "Creates and updates GitLab merge requests with concise descriptions, correct issue relationships, reviewers, draft state, and verified CI. Use when asked to open, update, assign, review, comment on, or prepare a GitLab merge request."
license: MIT
metadata:
  author: MRX Technology, Inc.
  version: "0.1.0"
  source: https://gitlab.com/mrs-electronics/dx/agent-skills
---

# GitLab Merge Requests

- To open a new MR, read [Creating an MR](reference/create.md).
- To edit an existing MR or post a comment, read [Updating an MR](reference/update.md).

## Shared checks

- Identify the GitLab project from the repository remote. Before switching branches, run `git status` and preserve existing changes and local commits. In an orb, review from the `workspace/repo` checkout and verify that it matches the fetched MR head; ask before disturbing existing work.
- When describing or reviewing changes, fetch the exact source and target refs. Use `git diff --name-status <target-ref>...<source-ref>` and `git diff <target-ref>...<source-ref> --`, not branch names, issue text, or the commit log as evidence. For opaque files, inspect the contents or describe only the file-level change.
- Prefer CI for verification. Run `glab ci lint` for CI configuration changes, check the relevant MR pipeline with `glab pipeline list`, and inspect failed jobs with `glab ci trace <job-id>`. Report pending or failed jobs; only claim a pass after the relevant pipeline succeeds.
- If asked for an MR proof video, upload the actual video in an MR comment and verify that it is accessible.
