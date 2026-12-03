# Update an MR

Read the current MR before making changes. Preserve user-authored text and leave titles, labels, assignees, and reviewers untouched unless the request calls for changing them.

## Update description

1. Create a temporary file.
2. Fetch the current description into the file: `glab mr view "$iid" --output json --jq '.description' > "$description_file"`.
3. Edit only the requested parts of the description.
4. Post the edited description: `glab mr update "$iid" --description-file "$description_file" --yes`.
5. Re-read the MR with `glab mr view "$iid"`. Confirm the description matches the edited file and the title, labels, assignees, and reviewers match what you read before the update.

## Post a requested comment

1. Create a temporary file with the contents of the comment.
2. Post the comment: `glab mr note create "$iid" --message "$(cat "$comment_file")"`.
3. Run `glab mr note list "$iid"` and confirm the newly posted comment appears on that MR with the expected text.
