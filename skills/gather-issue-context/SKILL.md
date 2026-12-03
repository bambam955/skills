---
name: gather-issue-context
description: "Reads GitHub and GitLab issues for implementation or investigation. Use when asked to work from an issue URL or number, not when an issue is only mentioned in passing."
license: MIT
metadata:
  author: MRX Technology, Inc.
  version: "0.1.0"
  source: https://gitlab.com/mrs-electronics/dx/agent-skills
---

# Gather Issue Context

1. Resolve the issue in the right repository. Pass the full URL when available; for a bare number, use the current repository unless the user specifies another. Read the body and discussion with `gh issue view --comments <issue>` or `glab issue view --comments <issue>`. For GitLab, fetch additional pages with `--page` if the discussion spans multiple pages. If you cannot read the body or comments, say what is missing.
2. Identify the acceptance criteria, constraints, and rollout notes. Follow links that could change the work, and check whether decisions in the comments revise the original description. Distinguish agreed changes from open suggestions.
3. If the issue is thin, inspect the relevant code, tests, or docs before asking. Ask only about unresolved decisions that would change the work.
