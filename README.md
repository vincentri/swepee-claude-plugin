# Swepee for Claude Code

Publish what Claude makes (pages, docs, slides, diagrams, tables, code changes, PDFs) to a link people open, comment on and approve without signing up. Their feedback comes back to Claude.

## Install

```
/plugin marketplace add vincentri/swepee-claude-plugin
/plugin install swepee@swepee
```

The first time a Swepee tool runs, a browser opens to sign in to Swepee (free) and pick Personal or a team. If it doesn't, run `/mcp`, select `swepee` and choose Authenticate, or run `/swepee:connect`.

## Commands

- `/swepee:review [what] [for whom]`: publish something and get a link to send.
- `/swepee:inbox`: what reviewers said since you last looked.
- `/swepee:fix [what]`: work through the open comments: shows you the plan first, marks each comment "working on it", publishes one new version, and replies in each thread with what changed. Reviewers can write `@agent …` in a comment to ask Claude directly; those come first.
- `/swepee:approve [what] [emails]`: ask people to approve. Each gets an email, and their approval counts when they approve signed in.
- `/swepee:connect`: connect your account, or fix the connection.

You can also just ask: "send this plan to dana@acme.com for approval", "any feedback on the launch page?", "fix what Dana asked for".

## Links

- Docs: https://swepee.com/docs
- Privacy: https://swepee.com/privacy
- Support: hi@swepee.com

## License

MIT. See [LICENSE](LICENSE).
