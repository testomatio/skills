---
name: requirements-states
description: >-
  Adds state specs to feature pages: for a feature whose behaviors describe a lifecycle, a limit or a
  retry, writes a formal spec in scripted-yaml ($state, $actions, $invariants) beside the page and names
  it in the page with a state comment, from which a build draws a state diagram. Use after feature pages
  are written or updated, or when the user asks for state flows, state diagrams or state specs.
metadata:
  author: Testomat.io
  version: 1.0.0
---

# Requirements states

A feature page lists behaviors one by one. Some features are about **order**: what can happen in which
state, and what must never happen whatever the order. For those, write a **state spec** beside the page.
`scripted-yaml test` checks it in every reachable state; a build draws it into the page as a diagram.

## Which features

Write a spec only when the feature's behaviors name one of these:

| Behaviors talk about | Example | The spec holds |
| --- | --- | --- |
| A status that changes | an order is pending, paid, refunded | a `status` field and the actions between its values |
| A limit or a counter | "Customer can save up to 5 cards." | a counted field, a guard, and the limit as an invariant |
| Retries or attempts | "A failed upload is retried 3 times." | an attempts field and what happens after the last one |
| Steps that unlock others | sign-up → verify email → sign in | a field per step, and guards that read them |

No spec for a feature that only shows, filters or formats things. Most features have none.

## Steps

1. For each feature page chosen above, write `{feature}.state.yml` in the same folder as the page:
   [references/format.md](references/format.md).
2. In the page, after `## Behaviors`, add:

   ```markdown
   ## States

   <!-- state: ./{feature}.state.yml -->
   ```

   One comment per spec. Never write the diagram: a build draws it after the comment and replaces it on every run
   (requirementbot does, in every command that writes pages).
3. Run `scripted-yaml validate {feature}.state.yml`, then `scripted-yaml test {feature}.state.yml`
   (`npx scripted-yaml` when it is not installed), and act on what it prints:
   - `ok` and `pass` lines: done.
   - An error: fix the file.
   - `FAIL` with `shortest way there: …`: these actions, in this order, break the rule. Check the source: if it
     really allows that order, it is a finding. Record it as a mismatch, as the skill that wrote the page records
     them; keep the invariant. Otherwise the spec is wrong: fix the guard.
   - `no reachable state allows "…"`: a guard or an earlier action is wrong.
   - `not checked in every state`: give the number a `max`.
4. `update`: a feature whose behaviors changed → change its spec the same way, then step 3. A feature with no
   page left → remove its spec.

## Rules

- Everything in a spec comes from the page's behaviors or the sources they come from. Nothing invented: a
  value the sources do not give is an open question, not a guess.
- Each invariant's `rule` is a behavior of the page, word for word.
- The same terms as the page: field names and values in the domain's words, in snake_case.
- Keep only the fields a rule or a guard reads. A spec is small: usually 1 to 3 fields and under 20 states.
- In a composed page, keep the comment with the path to the source's spec as it is.

## Check

- [ ] Every feature with a lifecycle, a limit or retries has a spec; the rest have none
- [ ] Each spec has a state comment in its page, under `## States`, and no hand-written diagram
- [ ] `scripted-yaml validate` prints `ok` and `scripted-yaml test` prints `pass`, or each `FAIL` is a recorded mismatch
- [ ] Every `rule` is a behavior of the page
