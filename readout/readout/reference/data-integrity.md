# Data integrity

What a number has to prove before it goes in a report.

## Every number traces to a source

A number appears in a report only if it can be located in `data/adoption.csv` or in `data/key-points.txt`. No exceptions.

That means no computed figures unless the computation is stated, no rounding that loses precision the source had, and no estimates presented in the same visual weight as measured values.

The `/readout trace` command exists specifically to enforce this after the fact. Anything it can't locate is a failure.

## Every number is paired with meaning

A metric on its own invites the reader to scrutinize the metric. A metric paired with what it means moves the conversation to the thing that actually matters.

Bad: `Weekly active use: 74%`

Better: `Weekly active use: 74%, up from 61%. Three business units crossed 70% for the first time.`

The second version is checkable and it tells the reader what to do with the number. The first is trivia.

## State the limits before anyone asks

Every report carries the caveats that apply to its data. Not buried, not in small type at the bottom. Stated plainly where the numbers are.

Common ones worth stating explicitly:

- Usage data typically lags by a day or two, so this is a trend, not a real-time count
- Data depends on telemetry being enabled, so any absolute count is a floor, not a total
- Usage measures activity, not benefit
- If a team got faster, the tool is one of several possible reasons, this report does not claim sole causation

Naming a limit before being challenged on it is what makes the rest of the numbers believable. A report that oversells gets one good cycle and then loses the room permanently.

## Distinguish measured from estimated

If something is estimated, label it as estimated, in the report, at the point where it appears. Never let an estimate inherit the visual authority of a measured figure by sitting in the same table with the same formatting.

## The rule about extrapolation

See `anti-patterns.md`. This is important enough to have its own entry there.
