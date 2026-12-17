# Testing

The scenario: you have just implemented a new product or feature via the
[`redeye`](./redeye.md) tool, and now you want to test it.

## [Property Catalog](https://ghuntley.com/agony#you-need-a-property-catalog)

>
> the folks at Antithesis have a skill pack you can use without the platform
>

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
