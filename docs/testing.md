# Testing

<details><summary><h2>Contents</h2></summary>

<!-- toc -->

- [you need a property catalog](#you-need-a-property-catalog)
  * [Install `research` skill](#install-research-skill)
  * [Install `hegel` skills](#install-hegel-skills)
- [Bombadil](#bombadil)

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

Hegel comes as Claude "plugins."

```
/plugin marketplace add hegeldev/hegel-skill
/plugin install hegel-skill@hegeldev
```

## Bombadil

```sh
npm i -D @antithesishq/bombadil
npx skills add antithesishq/bombadil --skill '*'
```

### 1. Generate the catalog

See [prompts/generate](./prompts/generate.md).

### 2. Use the catalog


