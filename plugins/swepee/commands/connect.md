---
description: Connect Swepee to your account, or fix a Swepee connection
---

Help the user connect Swepee.

1. Call `sign_in`. If it says they're signed in, tell them with which account and team.
2. If it fails or asks to authenticate, tell them to run `/mcp`, select `swepee` and choose Authenticate. A browser opens: they sign in to Swepee and pick Personal or a team. A free account is fine. Then call `sign_in` again to confirm.
3. If they published before signing in, offer to add those artifacts with `claim_artifact`, using the entries in `.swepee.json`.
