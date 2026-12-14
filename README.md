# Magnitude for Claude

Grounds business decisions, AI-transformation choices and improvement plans in your own company: its
business model, KPIs, evidence and improvement method, through the Magnitude connector. One install gives
you the connector and three skills that tell Claude when to use it, so you never have to mention Magnitude:

| Skill | Chats it catches |
|---|---|
| `magnitude-business-decisions` | pricing, terms, hiring, budgets, what to fund; how the business is doing; board and leadership review prep |
| `magnitude-ai-transformation` | which AI use cases first, AI strategy or roadmap, the business case for an AI rollout, what to delegate to an agent, stalled pilots |
| `magnitude-change-design` | planning, specifying or rolling out an improvement, choosing its KPIs, automating how your company runs a process |

You need a Magnitude account. After installing, connect the Magnitude connector and sign in.

## For an organization (Claude.ai, Cowork)

An Owner adds it once for everyone: **Plugins → Add → Sync from GitHub**, with this repository. Then set
the plugin's **Default access** to Installed by default. Each member connects the Magnitude connector and
signs in once. If your organization restricts custom connectors, allow Magnitude under Organization
settings → Connectors.

## For Claude Code

```
/plugin marketplace add commit-magnitude/magnitude-claude-plugin
/plugin install magnitude@magnitude
```

This repository is generated from the Magnitude product repository; changes made here are overwritten.
