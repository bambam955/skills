# Create an MR

## Workflow

1. Use the current focused branch as the source unless the user specifies another. Use the requested target or the project's default branch from `glab repo view`; ask if the target is still unclear. Check for an existing open MR with `glab mr list --source-branch <branch>`; update or report it instead of creating a duplicate.
2. Determine the GitLab issue(s) related to this MR. If not provided, look at the source branch name first, then `git log --oneline`. If the task is issue-related and you're still unsure, ask for the issue IDs. Read each related issue with `glab issue view <iid>`.
3. Review the source-target diff before writing the Markdown description in a temporary file:
   1. Look for MR templates in `.gitlab/merge_request_templates/`.
   2. If none are found, list and fetch templates with:

      ```bash
      glab api 'projects/:fullpath/templates/merge_requests'
      glab api 'projects/:fullpath/templates/merge_requests/<template-key>'
      ```

   3. Follow the default or requested template closely. If none exists, use [the fallback template](../templates/default-mr-description.template.md).
4. Create the MR with the completed description. Use the same source and target branches used for the diff. Open it as a draft unless the user or repository guidance specifies otherwise. Set assignees and reviewers according to the request and repository guidance; don't guess usernames or treat review as assignment.

   ```bash
   glab mr create --draft \
     --repo "$project" \
     --source-branch "$source" \
     --target-branch "$target" \
     --title "$title" \
     --description-file "$description_file" \
     --yes
   ```

5. Verify with `glab mr view <iid>` that the MR is open and the title, draft state, issue links, assignees, and reviewers are correct. Check with `glab mr diff <iid>` that the published diff matches the source-target comparison.

## Guidelines

- Use Conventional Commit format for the MR title. Choose the type and scope from the primary change in the diff, not from the issue or branch name. Ask if the primary change is unclear.
- Keep unrelated work out of the MR. Never mark it ready on your own.
- Link related issues with `Relates to #<issue-iid>`. Do not use `Closes` or pass `--related-issue`.
- Use repository-relative paths when referring to files. Summarize the changes in short bullets and include only review tasks grounded in the diff.
- Include `## Testing` only when reviewers need to test manually. Use a checklist of concrete steps, with commands and the review portal link when applicable. Do not add separate validation or review evidence sections.
