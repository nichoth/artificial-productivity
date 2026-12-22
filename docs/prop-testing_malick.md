# Prop Testing

These are notes on the
[@hikikomorphism docs](https://recursion.wtf/posts/proptest-swarms/).

_[Hardening Codebases](https://recursion.wtf/posts/proptest-swarms/)_ and
_[Maintainer Sympathy](https://recursion.wtf/posts/maintainer-sympathy/)_ are
human facing overviews of the
[proptest-campaign skill](https://github.com/inanna-malick/agent-skills/blob/main/skills/proptest-campaign/SKILL.md).

>
> [!NOTE]
> The skill files themselves are dense specifications written for agents. They
> are not easy to read for humans.
>

<details><summary><h2>Contents</h2></summary>

<!-- toc -->

- [Where Your Tokens Go](#where-your-tokens-go)
- [Context and the principal-agent problem](#context-and-the-principal-agent-problem)
- [Maintainer Sympathy](#maintainer-sympathy)
- [See Also](#see-also)

<!-- tocstop -->

</details>

## Where Your Tokens Go

[Spend tokens on scenario generators, not LLM analysis](https://recursion.wtf/posts/proptest-swarms#spend-tokens-on-scenario-generators-not-llm-analysis).

## [Context and the principal-agent problem](https://recursion.wtf/posts/proptest-swarms#lock-down-the-correctness-bugs-advisories-are-built-from)

The "principal-agent" problem is when the model wants to prove it did a good
job, so it takes the shortest path to a passing test.

It's best to split specification, code reading and testing into
different contexts.

## [Maintainer Sympathy](https://recursion.wtf/posts/maintainer-sympathy/)

[Use a fresh context](https://recursion.wtf/posts/maintainer-sympathy#draft-the-report-in-a-fresh-context-not-the-debugging-session)
to draft the report.

>
> Ask a forty-turn debugging session to polish itself into an issue or pull
> request and it writes like a student showing its work for partial
> credit—seventy-line writeups of ruled-out hunches and CYA checklist sign-offs
>

Use the [`write-reports`](https://github.com/inanna-malick/agent-skills/blob/main/skills/write-reports/SKILL.md)
skill. It keeps raw investigation logs on disk and drafts the outward report
in a fresh context from the minimal repro, using the project’s
native terminology.


## See Also

* [We won, what now? | Will Wilson](https://www.youtube.com/watch?v=9O6T-iyC4yA)
  (youtube.com)
* [@hikikomorphism.bsky.social post](https://bsky.app/profile/hikikomorphism.bsky.social/post/3n4xuptvw3c2a)
* [Hardening Codebases Against Agent Swarms](https://recursion.wtf/posts/proptest-swarms/)
* [Maintainer Sympathy](https://recursion.wtf/posts/maintainer-sympathy/)
* [`proptest-campaign` skill](https://github.com/inanna-malick/agent-skills/blob/main/skills/proptest-campaign/SKILL.md)
* [prop testing at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine)
* [github.com/inanna-malick/agent-skills](https://github.com/inanna-malick/agent-skills)
* [Property Testing with Agent Swarms](https://recursion.wtf/posts/agents-and-property-tests/)
