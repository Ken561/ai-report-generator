# Readout config

Written once per repo by `/readout init`. Everything here scopes the
other commands to this specific program rather than generic reporting.

## What this reports on

Claude Code and GitHub Copilot adoption across engineering teams in a
staged pilot. Currently five business units, rolled out in waves
rather than all at once.

## Who reads it, and what they decide from it

Engineering leadership. The decision they're usually making is whether
the next wave goes ahead on schedule, and whether any team needs
intervention before it does.

## Cadence

Monthly, generated in the first week covering the prior month.

## The metrics that actually matter

From `data/adoption.csv`:

- **Activation**, the count of assigned seats with a non-empty
  `first_use`. Anything at zero is an onboarding gap, not a
  preference signal.
- **Active weeks**, from `active_weeks_q3`. The habit measure. More
  meaningful than activation on its own.
- **Primary surface**, from `primary_surface`. Whether people reached
  past completions into chat and agent workflows. Completions-only is
  the population most likely to churn.
- **Business unit spread**, from `business_unit`. Which waves are
  landing and which need attention before the next one goes.

Seat count alone is not a metric. It says procurement happened, nothing
more.
