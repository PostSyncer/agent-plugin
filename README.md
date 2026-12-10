# PostSyncer agent plugin

Schedule, publish and analyze social media posts from your AI agent. PostSyncer posts to 14 networks: X (Twitter), Instagram, Facebook, LinkedIn, TikTok, YouTube, Threads, Bluesky, Mastodon, Pinterest, Telegram, Google Business Profile, Slack and Discord.

This repository is an [Agent Plugins](https://agent-plugins.org) 1.0 package. It works in Hermes Agent, Kiro and other clients that read the format. It holds three things:

- `plugin.json`, the manifest.
- `mcp.json`, which points your agent at the hosted PostSyncer MCP server, `https://postsyncer.com/mcp`.
- `skills/postsyncer/SKILL.md`, which teaches the agent the PostSyncer workflow: workspaces and brand voice, connected accounts, posts (publish now, schedule, draft, repeat), threads and first comments, approvals, media, saved snippets, campaigns and labels, comments and Google reviews, webhooks, analytics, the team, notifications, blog-to-social feeds and products.

There is no local code in this package. The tools come from PostSyncer's server.

## Install

You need a PostSyncer account. The Free plan includes the MCP server: [sign up at postsyncer.com](https://postsyncer.com).

### Hermes Agent

```bash
hermes plugins install PostSyncer/agent-plugin --no-enable
hermes plugins enable postsyncer
hermes mcp login postsyncer
```

The last command opens the PostSyncer sign-in page in your browser. Sign in and click **Allow**. Hermes registers itself with PostSyncer and stores the token, so you never paste an API key (OAuth 2.1 with PKCE and dynamic client registration). It waits five minutes for you to finish; if the time runs out, run the command again.

Then ask Hermes something like "List my PostSyncer workspaces". Hermes asks you to approve each PostSyncer tool call (once, for the session, or always). The skill is also there as the `/postsyncer:postsyncer` command.

### Kiro

1. Open a project folder in Kiro (the Powers list only shows up with a project open).
2. Open the Kiro panel, go to **Powers** and click **Add Custom Power**.
3. Choose **Import power from a repository URL**, paste `https://github.com/PostSyncer/agent-plugin` and press Enter.
4. Under **MCP Servers**, the PostSyncer server now has an **Authenticate** button. Click it, sign in to PostSyncer in your browser and click **Allow**. The server gets a green check when it's connected.

Then ask Kiro something like "List my PostSyncer workspaces". Kiro asks before it uses the power's tools (Allow, Deny or Always deny). The power turns on when you mention PostSyncer, social media posts, scheduling or any of the networks above.

### Other clients

Point your client at this repository, or add the MCP server yourself with the URL `https://postsyncer.com/mcp` and copy `skills/postsyncer` into your skills folder. Setup steps for ChatGPT, Claude, Cursor, Codex, Gemini CLI and other agents are in the [MCP docs](https://postsyncer.com/docs/mcp/overview).

## What to know before you install

- Every tool call goes over HTTPS to PostSyncer's hosted server (`postsyncer.com`) and acts on your PostSyncer account, with the role you have in each workspace.
- You sign in with OAuth in your browser. No API key goes in any file in this package. Your agent stores the OAuth token in its own credential store.
- Some tools change things outside your computer. Published posts go out to your connected social accounts. Other tools reply to, hide or delete comments, reply to Google reviews, delete posts and media, invite or remove team members, and create webhooks.
- Hermes Agent: `plugin.json` marks the server as untrusted, so Hermes asks you before every PostSyncer tool call, read-only ones included, and refuses them in unattended runs (cron and the messaging gateway).
- A few tools spend PostSyncer AI credits: video and X post analysis, AI reply drafts for the inbox, and blog feeds that write posts with AI. Those answers are written by AI models PostSyncer runs.
- The server sends the tool list when your agent connects. New tools can appear without a new version of this package.
- This package collects no telemetry and runs no shell commands or background processes.

## Privacy and support

- Privacy policy: https://postsyncer.com/privacy-policy
- Terms of service: https://postsyncer.com/terms-of-service
- Support: support@postsyncer.com
- Docs: https://postsyncer.com/docs

## License

MIT. See [LICENSE](LICENSE).
