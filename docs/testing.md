# Testing

<details><summary><h2>Contents</h2></summary>

<!-- toc -->

- [you need a property catalog](#you-need-a-property-catalog)
- [0. Prerequisites](#0-prerequisites)
  * [Install `research` skill](#install-research-skill)
  * [Install `hegel` skills](#install-hegel-skills)
  * [Install `bombadil` skills](#install-bombadil-skills)
- [1. Generate the catalog](#1-generate-the-catalog)
- [2. Use the catalog](#2-use-the-catalog)
  * [More](#more)

<!-- tocstop -->

</details>


The scenario: you have just implemented a new product or feature via the
[`redeye`](./redeye.md) tool, and now you want to test it.

## [you need a property catalog](https://ghuntley.com/agony#you-need-a-property-catalog)

>
> the folks at Antithesis have a skill pack you can use without the platform
>

The skill pack will walk through your codebase and generate a
property catalogue.

Once you have that property catalog, you can use it, in conjunction with the
Bombadil and Hegel skill packs, to generate high value tests.

## 0. Prerequisites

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

### Install `bombadil` skills

```sh
npm i -D @antithesishq/bombadil
npx skills add antithesishq/bombadil --skill '*'
```

## 1. Generate the catalog

See [prompts/generate](../prompts/generate.md).

## 2. Use the catalog

>
> Alright, sweet. So now you've got a property catalogue.
>

See [prompts/verify.md](../prompts/verify.md).



### More

After implementing the fix for all tikcets created via the property tests,

```
/hegel-review
```


