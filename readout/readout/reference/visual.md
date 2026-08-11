# Visual

Constraints for the generated HTML.

## Self-contained, always

Inline CSS. No external stylesheets, no external fonts, no scripts, no network calls of any kind.

The test: the file gets forwarded as an email attachment, opened on a laptop with no internet, and looks exactly right. Anything that breaks that test doesn't go in.

## Structure

- Single column, max width around 760px, centered
- System font stack, no webfonts
- Base size 15px, line height around 1.6
- Section headings small, uppercase, letter-spaced, in a muted color. The heading is a wayfinding device, not a design element competing with the content

## Color

Restrained. Color carries meaning here, it isn't decoration.

- One accent, used for the header rule and section labels
- Green only for genuinely positive status
- Amber only for genuine warnings
- Red only for genuinely blocked items

If every metric card is colored, color has stopped carrying information. Most numbers should be neutral, and the one that isn't should stand out because of it.

## Tables over prose for status

Milestone and metric data goes in a table. A reader scanning for one line item finds it faster in a table than in a paragraph, and a table makes a missing value visible rather than letting it be quietly omitted.

## What not to do

- No charts rendered as images, they break in email clients and can't be read by anything else
- No collapsible sections, the report should be fully readable in one pass and printable
- No logos or branding blocks, this is an internal document not a deliverable
- No progress bars where a percentage would do

## Print

Include a print stylesheet. Someone will print this or save it to PDF, and a report that only works on screen has failed at the point it matters most, which is usually a meeting.
