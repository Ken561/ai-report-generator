# Connecting real data sources

How to wire this up to a live Jira source instead of the sample file, and how a finished report's data can feed downstream into Tableau or Power BI. Written from what's actually documented as of mid-2026. MCP tooling moves fast, so verify current details against each vendor's own docs before you set anything up for real.

## Jira, through Atlassian's official MCP server

Atlassian ships an official, hosted remote MCP server, sometimes called the Rovo MCP Server. You don't install or run anything yourself, it's hosted on Atlassian's side and you just point a compatible client at it.

**Endpoint:** `https://mcp.atlassian.com/v1/mcp`

**Auth:** OAuth 2.1. You point your client at the endpoint, a browser tab opens for you to approve access, and from then on every action runs under your own Jira permissions, nothing more than what you could already see and do yourself.

**What it actually exposes:** JQL search, individual issue detail lookups, issue creation and updates, comments, sprint and epic data, plus the equivalent surface for Confluence and Compass if you use those too.

**Setting it up for this skill:**

1. Confirm your Atlassian admin has the Rovo MCP Server enabled for your site, this is usually an admin-level toggle, not something an individual user turns on alone
2. In whatever client you're running this skill through, Claude Desktop, Claude Code, or another MCP-compatible agent, add the Atlassian endpoint as a remote MCP connection
3. Complete the OAuth flow once, it persists after that
4. Update the instructions in `SKILL.md` to query live instead of reading `context/milestones.md`, a JQL query scoped to your actual project key and a date range covering the reporting period is the right shape, something like project issues updated or resolved since the last report date

**The honest limitation:** this server gives you real, live data, but it doesn't know what a "milestone" means in your specific Jira setup, that's usually an epic, sometimes a fix version, sometimes a custom field, depending on how your instance is configured. You'll need to tell the skill which one your org actually uses.

## Tableau

Tableau has shipped an official MCP server, but it's intentionally narrow right now, read-oriented, focused on querying and discovering already-published data sources and workbooks rather than a full authoring or administration surface. There are also community servers with a broader tool set if the official one doesn't cover what you need, worth checking current options before committing to one.

**What this is actually useful for here:** not pulling data into the report directly, this skill already gets its numbers from Jira or the local file. The more realistic use is the other direction, pushing the metrics this skill already gathered into a Tableau data source so they show up in an existing dashboard alongside other program data, rather than living only in a one-off HTML file.

## Power BI

Power BI has both an official Microsoft-maintained MCP server, hosted, and built to query Power BI semantic models directly using natural language that gets translated into DAX, and a well-regarded community server focused specifically on semantic model authoring, creating measures, documentation, and bulk renaming through the XMLA endpoint.

**Where this fits the same report:** if metrics from this skill's output need to live inside an existing Power BI report your leadership already checks, rather than a standalone HTML file, the semantic-model-focused server is the one to look at, since it's built for writing into a model, not just reading from one.

## The honest recommendation

Don't try to wire up all three at once. Start with Jira, since that's the actual data source this skill depends on to be useful. Treat Tableau or Power BI as a second step, only worth doing once someone's actually asking for these numbers inside a dashboard they already look at, rather than building the connection speculatively before anyone's asked.
