---
name: status-report-generator
description: Generate a self-contained HTML status report by combining hand-written key points with milestone and metric data. Use when asked to generate a status report, milestone report, progress report, or leader update, especially on a recurring cadence.
license: MIT
---

# Status report generator

Produce one finished, self-contained HTML file that reads as a real status report, not a data dump. The report leads with what a human decided matters, then backs it with the actual milestone and metric data.

## Before you generate anything

Read these three things, in this order:

1. `context/key-points.txt`, the hand-written call-outs for this reporting period
2. `context/milestones.md`, or a live Jira query if an MCP connection is configured, see the section below
3. `templates/report-template.html`, the structural and style reference

Do not generate a report from milestone data alone. If `context/key-points.txt` is empty or missing, stop and ask for it rather than inventing call-outs. A report with real numbers and fabricated narrative is worse than no report, because it reads as authoritative either way.

## Gathering milestone and metric data

**If a Jira MCP connection is available**, query it directly rather than relying on the static sample file. Pull:

- Epic or initiative status and percent complete
- Issues completed since the last report, by title and ID
- Issues currently in progress, with their status
- Anything blocked, and how long it's been blocked

Use JQL scoped to the relevant project or epic and a date range matching the reporting period. Don't pull the entire backlog, that produces noise, not signal.

**If no MCP connection is configured**, read `context/milestones.md` as a stand-in. Note in the generated report, in an HTML comment near the top, which source was used, live Jira data or the local file, so nobody mistakes a test run for a real report.

## Structuring the report

Follow this section order every time. The consistency matters more than any single section, a reader should be able to jump straight to what they need without relearning the layout each cycle.

1. **Header.** Report title, the reporting period, generation date.
2. **Executive summary.** Two to three sentences, pulled from and consistent with `key-points.txt`, not a generic restatement of the milestone data.
3. **Call-outs.** The hand-written items from `key-points.txt`, presented as the human wrote them. Light formatting only, don't rewrite someone's judgment into corporate voice.
4. **Milestones.** Status per epic or initiative, percent complete, what shipped this period, what's in progress.
5. **Metrics**, if any are present in the source data. Numbers alone are not a section, pair each one with what it means, the way `key-points.txt` frames it.
6. **Needs attention.** Anything blocked or at risk. If nothing genuinely needs attention, say so plainly rather than manufacturing a risk to fill the section.

## Generating the HTML

Use `templates/report-template.html` as the structural and styling reference, not a literal find-and-replace target. Match its layout, its section order, and its visual style, but write fresh HTML content for each report rather than mail-merging into fixed placeholders. This matters because milestone counts and call-out lengths change every cycle, a rigid template breaks the moment content doesn't fit the shape it expected.

Requirements for the output:

- Fully self-contained. Inline CSS, no external stylesheets or scripts, no network calls. It needs to open correctly as a standalone file, forwarded as an email attachment, with nothing missing.
- No em dashes anywhere in generated content.
- Every number in the metrics or milestones section must trace back to the source data. Never estimate or round in a way that isn't in the source.
- Save the output as `reports/status-report-YYYY-MM-DD.html`, creating the `reports/` directory if it doesn't exist.

## What this skill will not do

It will not write the call-outs for you. It will not invent a metric that isn't in the source data. It will not manufacture a risk or a win to make a section feel complete. The judgment stays with whoever wrote `key-points.txt`. This skill's job is assembly and consistency, not narrative.
