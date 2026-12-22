# Artificial Productivity

How to use these things.

I have had success with splitting things into a **planning stage**
followed by an **implementation stage**. The implementation phase can be kind
of synchronous/interactive, or can be a fully auto Ralph loop.

<details><summary><h2>Contents</h2></summary>

<!-- toc -->

- [The Plan](#the-plan)
  * [obra/superpowers](#obrasuperpowers)
  * [`speckit`](#speckit)
  * [ed3dai/ed3d-plugins](#ed3daied3d-plugins)
  * [Plan Mode](#plan-mode)
- [The Ralph Loop](#the-ralph-loop)
  * [The Details](#the-details)
- [Testing](#testing)
- [See Also](#see-also)
  * [Pages](#pages)
  * [Writing](#writing)
  * [Video](#video)

<!-- tocstop -->

</details>

## The Plan

Models have a limited context window. You want to use the plan phase to
create a written document that another instance can easily follow. You
want short, discrete tasks.

The plan is where the real 'work' happens. It's where you create your
specs. The execution can usually switch to a cheaper model to save tokens.

### [obra/superpowers](https://github.com/obra/superpowers)

See
[the basic workflow](https://github.com/obra/superpowers#the-basic-workflow)
-- `brainstorming` command and `writing-plans` command.

---

### [`speckit`](https://github.com/github/spec-kit)

`specify`, `plan`, `tasks`, `implement`, in that order.

* The blog post -- [Spec-driven development with AI: Get started with a
  new open source toolkit][speckit-blog]
* [the repo](https://github.com/github/spec-kit)

---

### [ed3dai/ed3d-plugins](https://github.com/ed3dai/ed3d-plugins)

See [`plan-and-execute` command][ed3d-command].

* [github.com/ed3dai/ed3d-plugins](https://github.com/ed3dai/ed3d-plugins)

These plugins are nice because they tend to give you specific instructions
about what to do next, ie what to do after the `plan` phase -- things like
`/clear` the context window, then tell the next machine to read the doc at
`abc/123.md`. Note the chart for the `plan-and-execute` plugin:

```
Rough Idea
    │
    ▼
/start-design-plan  ──────► Design Document (committed to git)
    │
    ▼
/start-implementation-plan ──► Implementation Plan (phase files)
    │
    ▼
/execute-implementation-plan ──► Working Code (reviewed & committed)
```

Each step breaks it into pieces.

---

### Plan Mode

Just type `/plan`. Instruct it to create a written list of tasks.

* [How plan-mode and four slash commands turned Claude Code from
  unpredictable to dependable][reddit-plan]


----------------


## The Ralph Loop

<img
  width="300"
  alt="image"
  src="image.png"
/>

I highly recommend [this video][ralph-video-intro].

The name *Ralph Wiggum Loop* made me think it was a joke or something, but
it's actually a kind of sophisticated protocol for optimizing the "context
window". These things perform better with smaller amounts of context. The
Ralph loop is about breaking down a problem into many small, atomic tasks
that can be completed before the context window fills up too much.

> compaction is the devil

It is a bash loop.

Good old bash.

It creates an agent, the agent aims to complete 1 task, then it kills the
agent and starts a fresh one. That way the context never becomes overly
saturated.

It has this basic form:

```sh
while :; do cat PROMPT.md | claude ; done
```

Of course there is more to it than that. The video is the best intro imo.

See [this gist][gist] for a more realistic example of a loop, and also
[nearestnabors/ralph-wiggum-loop-starter][starter].

* [nichoth/ralph][ralph]
* [nearestnabors/ralph-wiggum-loop-starter][starter]
* [gist][gist]
* [snarktank/ralph][snarktank]

### The Details

#### 1. [Define requirements][ralph-reqs]

Have the agent interview you to determine the PRD document. I have a *skill*
installed in my `~/.claude/skills` directory at path
`~/.claude/skills/prd/SKILL.md`. That's how you install a skill, btw. You just
paste some markdown to a specific location in your home directory.

See [skills/prd][prd-skill].

#### 2. Further refine the PRD into discrete tasks

I've been using [a `ralph` skill][ralph-skill] for this.


-----------------


## Testing

See [./docs/testing](./docs/testing.md).

1. Install property testing skills
2. generate properties
3. test
4. fix broken things


------------------------------------------------------------


## See Also

* [nearestnabors/ralph-wiggum-loop-starter][starter]
* [Navigator's Guild](https://discord.gg/CsFQRPry), a Discord server
* [ed3d.net](https://discord.gg/UfGPSQAye), Discord server
* [Impeccable](https://impeccable.style/) -- Design fluency for AI
  harnesses (this is good)
* [Ralph Audit Loop (OpenAI Codex)][codex-audit]
  "It runs a long-lived, autonomous, read-only code audit: the agent
  documents problems, but does not modify your repo."
* [ralphworkflow.com](https://ralphworkflow.com/)
* [thedevlog.rebase.blog/links](https://thedevlog.rebase.blog/links/)
* [nichoth/ralph][ralph]


### Pages

* [A love letter to Pi](./docs/pi.md)
* [A spec is four documents in a trench coat](./docs/lifecycle.md)
* [`redeye`](./docs/redeye.md)
* [Chatto is Robots](./docs/chatto.md)
* [Prop Testing via Antithesis Skills (ghuntley.com)](./docs/prop-testing_antithesis.md)
* [Prop Testing via `@hikikomorphism` skills](./docs/prop-testing_malick.md)


### Writing

* github.com/ghuntley -- [The Ralph Playbook][ghuntley-playbook].
* [The Ralph Playbook 2](https://claytonfarr.github.io/ralph-playbook/)
* [everything is a ralph loop](https://ghuntley.com/loop/)
* [repomirror/repomirror.md][repomirror]
* [github.com/nichoth/ralph][ralph] -- an expanded form of this document
* [github.com/snarktank/ralph][snarktank]
* [automatically verifying software via loops of agony](https://ghuntley.com/agony/)


### Video

* [The Ralph Video][ralph-video]
* ["starts with a conversation"][video-1]
* ["It's a dance. This is how you build your specifications."][video-2]
* ["Today we're going to create specs"][video-3]
* ["How do you build specs? It's really simple"][video-4]
* ["This is now my pin"][video-5]
* ["Show you how you create specs"][video-6]
* [We won, what now? | Will Wilson](https://youtu.be/9O6T-iyC4yA)

[speckit-blog]: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/
[ed3d-command]: https://github.com/ed3dai/ed3d-plugins/blob/main/plugins/ed3d-plan-and-execute/README.md
[reddit-plan]: https://www.reddit.com/r/ClaudeAI/comments/1m7zlot/how_planmode_and_four_slash_commands_turned/
[gist]: https://gist.github.com/nichoth/9030a82711e99876e25f6df40a07ec8d
[starter]: https://github.com/nearestnabors/ralph-wiggum-loop-starter
[ralph]: https://github.com/nichoth/ralph
[ralph-reqs]: https://github.com/nichoth/ralph#1-define-requirements
[prd-skill]: https://github.com/nichoth/ralph/blob/76a65bd0c87cb213f325f1df7fea0da14b6bd8af/skills/prd/SKILL.md
[ralph-skill]: https://github.com/nichoth/ralph/blob/702fa9e0755911284135f726d7f576791312ed33/skills/ralph/SKILL.md
[snarktank]: https://github.com/snarktank/ralph
[codex-audit]: https://gist.github.com/DMontgomery40/08c1bdede08ca1cee8800db7da1cda25
[ghuntley-playbook]: https://github.com/ghuntley/how-to-ralph-wiggum
[repomirror]: https://github.com/repomirrorhq/repomirror/blob/main/repomirror.md
[ralph-video]: https://youtu.be/4Nna09dG_c0
[ralph-video-intro]: https://youtu.be/4Nna09dG_c0?t=58
[video-1]: https://youtu.be/4Nna09dG_c0?t=532
[video-2]: https://youtu.be/4Nna09dG_c0?t=992
[video-3]: https://youtu.be/4Nna09dG_c0?t=721
[video-4]: https://youtu.be/4Nna09dG_c0?t=832
[video-5]: https://youtu.be/4Nna09dG_c0?t=784
[video-6]: https://youtu.be/4Nna09dG_c0?t=726
