# Chatto

See [Chatto is Robots](https://www.hmans.dev/blog/chatto-is-robots)

> I believe that writing and maintaining good skills contributes 90% to
> your agentic engineering success

> I’m going to describe some of my skills from the [Chatto
> repository][chatto-repo]

## Glossary and Architecture Inventory

> for any non-trivial project, you have to establish some language

> [inventory of terms used in the project and what they refer to][glossary]

## Architecture/Feature Decision Records

> The most useful skill by far is probably [adr][adr-skill].
> It instructs the agent to create and maintain a directory containing
> [Architecture Decision Records][adr-spec]

> The [fdr][fdr-skill] skill does [the same thing, but for
> features][fdr-docs] (things the users can see and/or interact with.)

> I start many larger features or architecture changes with hashing out
> an ADR or FDR together with the agent

## Letting the Agent write Documentation

> Large parts of Chatto’s documentation are written by my agents, with a
> [technical-writing][tech-writing-skill] skill in place

## Project Status

> skill recall and activation have been significantly more reliable with
> the OpenAI models

> I’m keeping the most important rules, very boringly, in my AGENTS.md files

> One that has proven extremely valuable time and again [...] is a line
> or two describing the current status of the project

> The extent to which this helps your agents make the right decisions
> about architectural changes, new features, or just the order in which to
> implement things is immeasurable.

## Empowering the Agent with Data

> When something unexpected happens, [...] I’m documenting these incidents,
> too: there is a postmortem skill that instructs the agent to maintain a
> log of postmortems, similar to the ADR and FDR inventories

## Tests and Lints

> I’ve made it a strict rule in my repository to cover every change, new
> feature, or bug fix with tests, and this test suite is the most important
> guardrail

> For frontend development, I have instructed the agents to keep an
> inventory of all Svelte components in a Storybook project

See [Storybook Workbench: audit vibe-coded UIs and find hidden bugs in
hours][storybook-workbench]

## Code Reviews

> the [chatto-pr-checklist][pr-checklist] skill specifically instructs the
> agent to call out changes to any of the sturdy bits


-----------------------------------------------------------------------

> the usual slop smell

New type of smell for 2025+ 


----------------------

## ADR vs FDR

> FDR are about what the app does (from the perspective of the user), ADR
> about how it works (ie. from the perspective of the developer.)

[chatto-repo]: https://github.com/chattocorp/chatto
[glossary]: https://github.com/chattocorp/chatto/blob/main/docs/GLOSSARY.md
[adr-skill]: https://github.com/chattocorp/chatto/tree/main/.agents/skills/adr
[adr-spec]: https://github.com/architecture-decision-record/architecture-decision-record
[fdr-skill]: https://github.com/chattocorp/chatto/blob/896c74b0fff0a2dba614acc5202e04236b33151b/.agents/skills/fdr/SKILL.md
[fdr-docs]: https://github.com/chattocorp/chatto/tree/main/docs/fdr
[tech-writing-skill]: https://github.com/hmans/skills/blob/a4c7fc0bdcf713e03b2cae68d54c6a09b7f2300f/skills/technical-writing/SKILL.md
[storybook-workbench]: https://evilmartians.com/chronicles/storybook-workbench-audit-vibe-coded-uis-and-find-hidden-bugs-in-hours
[pr-checklist]: https://github.com/chattocorp/chatto/blob/main/.agents/skills/chatto-pr-checklist/SKILL.md
