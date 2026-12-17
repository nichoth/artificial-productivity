## A spec is four documents in a trench coat

[link to bluesky post][bsky]

[See the full report][report]

---

> Specs rot at four different speeds

**A typical spec contains, all interleaved:**

- **Why we're building this** -- the product requirement.
- **How the system is structured** -- the architectural decision.
- **The order of operations** -- the implementation plan.
- **What "done" looks like** -- the contract.

1. product requirements change frequently
2. architecture stays in put for years
3. implementation plan is done when the PR is merged

> **Documentation should be layered by lifetime, not by topic**

---

### 1. product requirements

Keep them out of git. Use tickets, issue trackers.

### 2. Architectural Decisions

**Should** go in git. Captures _why_ decisions were made. Use
[MADR][madr].

### 3.  Implementation plans

Ephemeral; should **not** be committed to git.

### 4. Contracts

This is interface-first design.

---

### What this looks like in practice

| Layer | Lives in | Lifetime | Who reads it |
| --- | --- | --- | --- |
| Product requirements | Ticket system | Churns constantly | Humans, mostly |
| Architectural decisions | Git (MADR) | Append-only | Humans + agents |
| Implementation plan | Agent or scratch file | Dies with PR | Agent, briefly |
| Contract | Integration test suite | Enforced by CI | CI, agents, humans |

[bsky]: https://bsky.app/profile/nhirschfeld.bsky.social/post/3mrcegfs5ik2v
[report]: https://dev.to/nhirschfeld/stop-writing-specs-for-your-agents-3fan
[madr]: https://adr.github.io/madr/
