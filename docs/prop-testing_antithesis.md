# Testing

The scenario: you have just implemented a new product or feature via the
[`redeye`](./redeye.md) tool, and now you want to test it.

These are notes on the workflow descirbed here:
[huntley.com/agony](https://ghuntley.com/agony/).

<details><summary><h2>Contents</h2></summary>

<!-- toc -->

- [you need a property catalog](#you-need-a-property-catalog)
- [0. Prerequisites](#0-prerequisites)
  * [Install `research` skill](#install-research-skill)
  * [Install `hegel` skills](#install-hegel-skills)
  * [Install `bombadil` skills and CLI](#install-bombadil-skills-and-cli)
- [1. Generate the catalog](#1-generate-the-catalog)
  * [Properties](#properties)
  * [`faults` files](#faults-files)
- [2. Use the catalog](#2-use-the-catalog)
  * [Bombadil](#bombadil)
  * [Hegel](#hegel)
- [More](#more)
- [See Also](#see-also)

<!-- tocstop -->

</details>


## [you need a property catalog](https://ghuntley.com/agony#you-need-a-property-catalog)

>
> the folks at Antithesis have a skill pack you can use without the platform
>

The skill pack will walk through your codebase and generate a property catalog.

Once you have that property catalog, you can use it, in conjunction with the
Bombadil and Hegel skill packs, to generate high value tests.

## 0. Prerequisites

You don't need the Antithesis platform. You do need the bombadil CLI for
Bombadil specs.

### Install `research` skill

```sh
npx skills add antithesishq/antithesis-skills --skill antithesis-research
```

### Install `hegel` skills

```sh
npm i -D @hegeldev/hegel
```

Hegel comes with Claude "plugins."

```
/plugin marketplace add hegeldev/hegel-skill
/plugin install hegel-skill@hegeldev
```

### Install `bombadil` skills and CLI

```sh
npm i -D @antithesishq/bombadil
npx skills add antithesishq/bombadil --skill '*'
```

## 1. Generate the catalog

See [prompts/generate](../prompts/generate.md).

This will create a property catalog in
`antithesis/scratchbook/property-catalog.md`, and one file per property in
`antithesis/scratchbook/properties/`.

### Properties

Skill `/antithesis-research` writes `antithesis/scratchbook/property-catalog.md`
and `antithesis/scratchbook/properties/*.md`. Each property file is a
**claim about what should always be true**, for example,
"following a user creates at most one PDS record."

A property file explains why the claim matters and how it could break,
suggests instrumentation, lists open questions, and keeps an investigation log.
The **catalog** is an index, and includes priority and tier data.
When something gets fixed, the property is marked answered. It is not deleted.


### `faults` files

A fault is a property that a Hegel test actually showed to be broken. 
They go in `.scratch/faults/<issue>.md`. Each report includes the test that
caught it, a command to reproduce it, the root cause, severity and a
suggested fix. These files are temporary.

---

One property produces zero or more fault files.


---

## 2. Use the catalog

>
> Alright, sweet. So now you've got a property catalogue.
>

See [prompts/verify.md](../prompts/verify.md).

### Bombadil

Can run `bombadil` tests like:

```sh
bombadil browser test <url> spec.ts
```

### Hegel

Hegel tests run in your normal test runner, eg `tapzero`.

Hegel prints a `.reproduceFailure("...")` line. It also saves failures in
`.hegel/examples` locally,




## More

After implementing the fix for all tikcets created via the property tests,

```
/hegel-review
```

## See Also

* [automatically verifying software via loops of agony](https://ghuntley.com/agony/)
* [We won, what now? | Will Wilson](https://www.youtube.com/watch?v=9O6T-iyC4yA)
