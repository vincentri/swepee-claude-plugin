---
description: Publish something to Swepee and get a link to send for review
argument-hint: "[what to share] [for whom]"
---

Publish to Swepee for review: $ARGUMENTS

1. Work out what to share from the request and this conversation: a file, a plan, a page, a diff or something you just made. If it's unclear, ask one short question.
2. If it was published before (check `list_my_artifacts`, or `.swepee.json`), update that artifact with `update_artifact` and a `change_summary`. Otherwise use `publish_artifact` with a clear title and an `ask` telling reviewers what you need from them.
3. If the request names people who must sign off, set `required_approvers`, using their emails when known. If it says only certain people should comment, set `reviewers_only: true`.
4. Reply with the link to send (`review_url` when the page is view-only, else `share_url`), who it's for, and what reviewers are asked to do. Offer the background watch command if the result includes one.
