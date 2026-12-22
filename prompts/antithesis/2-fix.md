Fix the faults I approved in `.scratch/faults/_index.md`, one at a time.
The tests already exist. Do not write new ones unless a fault has none.
Do not run anything on the Antithesis platform.

For each fault:

1. REPRODUCE. Replay the recorded failure and watch it fail. If it doesn't
   reproduce, mark it `unreproduced` and move on. Do not guess at a fix.
2. TRIAGE. Decide from evidence: bug in the code, or bug in the test?
   If it's the test, stop and write up why. I decide.
3. FIX the root cause. Check whether other open faults share it.
4. VERIFY. Replay the failure, then do a fresh run with a raised case count
   or time limit, then run the full test suite.
5. PIN. Keep the Hegel counterexample as an explicit `.example(...)`.
   Keep the Bombadil trace.
6. RECORD the status and evidence in the fault file. One commit per fault.

NEVER weaken, skip, or delete a property, narrow a generator, or add a
tolerance or retry to make a test pass.

When done, write a summary in local file `.scratch/faults/_status.md`.
