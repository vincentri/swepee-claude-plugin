---
description: Ask specific people to approve something on Swepee
argument-hint: "[what] [approver emails]"
---

Get sign-off through Swepee: $ARGUMENTS

1. Find the artifact (`list_my_artifacts`, or `.swepee.json`), or publish it first if it isn't on Swepee yet.
2. Set `required_approvers` to the people named. Use email addresses: Swepee emails each of them the link, and their approval counts only when they approve signed in with that email. If you only have names, ask the user for emails, or warn that anyone with the link could approve under a plain name.
3. Tell the user who was asked, that each person gets an email, and that approvals start over when a new version is published. Offer to check back with `get_artifact_feedback`, which lists who it's still waiting on.
