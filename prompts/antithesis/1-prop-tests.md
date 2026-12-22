I want you to swarm agents that communicate with each other.
Goal: a test suite. We've got properties in
`antithesis/scratchbook/property-catalog.md`, and it's your job to do chaos
testing. Anything that can possibly go wrong on the web platform is on the
table. There are no limitations. Create property based tests in
[Hegel|Bombadil] using the [Hegel|Bombadil] skill packs. Do not run a workload
on the Antithesis platform.

IMPORTANT: Do not implement fixes when you find the problems. Instead write
them to a report as separate markdown files in `.scratch/faults/<*.md>` so I can
decide what to do next, and create an index page at `.scratch/faults/_index.md`
with a summary of the findings.

Each fault report must include: the property, the test file, the exact repro
command, and the Hegel reproduceFailure blob or Bombadil trace.
Save traces in `.scratch/faults/traces/`. For chaos faults, include the script
that injects the fault.

ALSO IMPORTANT: You may use web search tools if need be,
but generally restrict your outbound network connectivity.
