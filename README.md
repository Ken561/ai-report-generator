# ai-report-generator

A skill that generates a clean, self-contained HTML status report from whatever context is sitting in this repo, key points you wrote by hand, milestone and metric data pulled live from Jira through MCP, whatever's there.

## Why I built this

Every enablement program eventually needs a recurring status report, and every recurring status report eventually becomes the thing that gets rushed at the end of a busy week. I've written the "leader update" template by hand before, the one that pairs a usage trend with a real workflow outcome instead of just dumping numbers. This is the automated version of that same discipline, a skill that does the assembly so the only thing left for a person to do is write the two or three sentences only a human actually knows, the call-outs, the read on what a number means, the thing worth someone's attention.

This isn't meant to replace judgment. It's meant to remove the part of the job that's just mechanical, gathering data from three places and formatting it consistently, so the time goes into the part that actually needs a person.

## What's in here

| Path | What it is |
| --- | --- |
| [SKILL.md](SKILL.md) | The actual skill. Instructions an agent follows to gather context and produce the report |
| [context/key-points.txt](context/key-points.txt) | Sample input, the kind of hand-written call-outs a person would drop in before running the skill |
| [context/milestones.md](context/milestones.md) | Sample milestone data, standing in for what a live Jira connection would supply |
| [templates/report-template.html](templates/report-template.html) | The structural and style reference the skill builds from |
| [docs/mcp-setup.md](docs/mcp-setup.md) | How to actually connect Jira, and how a report's data can feed into Tableau or Power BI downstream |
| [.github/workflows/generate-report.yml](.github/workflows/generate-report.yml) | A stub for running this on a schedule instead of by hand |

## How it actually works

Three inputs, one output.

**Key points**, a plain text file you write yourself. Whatever needs a human voice, what actually happened, what's worth someone's attention, the read on a number that a dashboard can't give you. This is the part no automation should touch.

**Milestones and metrics**, either a local file for testing, or live from Jira once the MCP connection is set up. Status, percent complete, what shipped, what's in flight.

**The template**, which sets the actual shape of the report, executive summary first, then the call-outs a human wrote, then milestones, then what needs attention, in that order, every time, so a reader doesn't have to relearn the structure each cycle.

The skill reads all three and produces one finished HTML file. No build step, no dependencies, just something you can open in a browser or forward as an attachment.

## Quickstart

1. Drop your own call-outs into `context/key-points.txt`, replacing the sample content
2. Either edit `context/milestones.md` by hand, or connect Jira through MCP so the skill can pull it live, see [docs/mcp-setup.md](docs/mcp-setup.md)
3. Point Claude Code, or any agent that can read this skill, at the repo and ask it to generate the report
4. It reads the context, follows the template's structure, and writes a new HTML file

## What's real here and what's illustrative

`context/milestones.md` is sample data. In actual use, that file either gets hand-maintained, or a live Jira MCP connection supplies the same shape of information directly, no separate export step. `docs/mcp-setup.md` walks through both paths honestly, including what Jira's MCP server can and can't do without you having to guess.

## License

MIT for code, CC BY-SA 4.0 for documentation.
