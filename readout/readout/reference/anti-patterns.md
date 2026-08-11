# Anti-patterns

The specific tells that make a status report untrustworthy. Most of these are things a model will do enthusiastically unless told not to, which is why they're written down.

## The manufactured risk

An empty "needs attention" section feels incomplete, so something gets invented to fill it. Usually phrased vaguely enough to be unfalsifiable: "continued focus needed on adoption momentum."

Why it's corrosive: it trains the reader that the risk section is decoration. When a real risk appears, it reads the same as the filler and gets skimmed past.

**Instead:** say nothing is blocked. That's a real finding and it costs nothing to state.

## The extrapolated time-saved figure

The math is always some version of: minutes saved per person, times headcount, times working days. It produces an enormous, very quotable number.

Why it's indefensible: it assumes the saved time converts into output, assumes the per-person saving is uniform, and compounds any measurement error by the size of the entire org.

**Instead:** report one specific workflow with a measured before and after. Do not multiply it by headcount and call the result value.

## Usage without a workflow behind it

A dashboard of activation and active-use numbers with no accompanying story about what actually got easier.

Why it fails: usage is the proxy, not the point. A high-usage seat producing output nobody ships is not a win, and a report that can't tell the difference isn't measuring anything useful.

**Instead:** pair the usage trend with the specific process that changed, what it used to cost, what it costs now, and which team owns it.

## The report that could be any period

Every section describes the current state. Nothing says what moved. Read two consecutive reports side by side and you can't tell which is which without checking the date.

Why it fails: if the report doesn't say what changed, the reader has to do that work themselves, and they won't.

**Instead:** the "what changed" section leads. Use `/readout diff` to find the deltas rather than eyeballing them.

## The silently dropped call-out

Last period flagged a problem. This period simply doesn't mention it. Nobody resolved it, nobody decided to stop tracking it, it just stopped appearing.

Why it's the worst one on this list: it's invisible. Nothing in the report signals that something fell off.

**Instead:** `/readout diff` checks for unresolved prior call-outs specifically. Anything from last period that isn't resolved gets carried forward or explicitly closed.

## Fluency mistaken for accuracy

Generated prose reads confidently regardless of whether the underlying claim is supported. The more polished the sentence, the less likely anyone questions the number inside it.

Why it's dangerous in this specific context: a status report is read by people who weren't in the weeds and have no independent way to catch a plausible-sounding wrong figure.

**Instead:** run `/readout trace` before the report goes anywhere that matters. Confidence in the writing is not evidence of correctness in the data.

## The narrative that outruns the data

The call-outs claim a trend the numbers don't actually support, or the summary characterizes a change as significant when the underlying delta is noise.

**Instead:** if the human-written call-outs and the data disagree, say so in the report rather than smoothing it over. That disagreement is usually the most interesting thing in the period.
