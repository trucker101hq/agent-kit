# Trucker101 for AI agents

Skills and MCP servers from [Trucker101](https://trucker101.com/), an independent directory of US CDL (commercial driver's license) schools. Free, read-only, no key.

| Skill | What it does |
|---|---|
| [find-cdl-school](skills/find-cdl-school/SKILL.md) | Finds CDL schools near a city or ZIP code that accept the public |
| [check-cdl-school-status](skills/check-cdl-school-status/SKILL.md) | Checks whether a school is on the FMCSA registry, under review or was removed |
| [cdl-practice-questions](skills/cdl-practice-questions/SKILL.md) | Quizzes someone for the CDL knowledge tests, with sources |

Install the skills:

```
npx skills add trucker101hq/agent-kit
```

## Connect the MCP servers

- `https://trucker101.com/mcp`: schools, registry status, practice questions
- `https://trucker101.com/mcp/guides`: guides on cost, time, disqualifications and state-by-state steps

In Claude Code:

```
claude mcp add --transport http trucker101 https://trucker101.com/mcp
```

Other clients: add the address as a remote streamable HTTP server. `mcp.json` and `plugin.json` follow the [Agent Plugins](https://agent-plugins.org/) format. REST API and examples are in the [developer docs](https://trucker101.com/developers/).

## About the data

School records come from the FMCSA Training Provider Registry and are refreshed daily. Providers report their own details, so confirm a school at <https://tpr.fmcsa.dot.gov/> before paying. Trucker101 is not affiliated with FMCSA. Practice questions are original, not real test questions.

Questions or corrections: <https://trucker101.com/about/#contact>
