# The ARL factory

Three seats in one BAND Desktop room. Each seat has one job and one thing it refuses to do.

| Seat    | Owns                         | Never does                              |
| ------- | ---------------------------- | --------------------------------------- |
| Planner | the plan and its order       | writes product code, marks work done    |
| Builder | code and tests for one item  | changes the plan, weakens a check       |
| Checker | the verdict on every item    | edits code, passes work it did not run  |

## How work moves

1. The job is pasted into the room. The Planner turns it into numbered work items, each with
   the way the Checker will know it is done.
2. The Builder takes one item, makes the smallest change, runs the checks and hands over with
   the exact command that runs them.
3. The Checker starts from a clean copy at the named commit, runs the checks itself and reads
   the change. Passed goes back to the Planner for the next item; failed goes back to the
   Builder with the failing output.
4. The loop ends when every item is passed and the job's own checks pass on a clean copy.

## The idea behind it

The seat that builds is never the seat that says the work is good. The Checker re-runs the work
from a clean copy and records what it ran: the commit, the command, the exit code and a hash of
the output. That is the rule ARL Protocol applies to AI work in general, here inside one room.

## Mandates

The mandates in `mandates/` are generic. They name no endpoint, field or error code of any
task; the task goes in the job pasted into the room.

## What we reused

To be filled in during the build window: models, libraries and earlier tools.

## Room export

To be added after the run: the export of the BAND Desktop room the band worked in.
