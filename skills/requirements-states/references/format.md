# State spec format

A state spec is a scripted-yaml file with three keywords. Example, `save-card.state.yml` beside `save-card.md`:

```yaml
$state:
  cards: { type: integer, default: 0, min: 0, max: 6, about: Saved cards of one customer. }

$actions:
  save_card:
    when!: state.cards < 5
    set:
      cards!: state.cards + 1
  remove_card:
    when!: state.cards > 0
    set:
      cards!: state.cards - 1

$invariants:
  card_limit:
    rule: Customer can save up to 5 cards.
    holds!: state.cards <= 5
```

## Keywords

- **`$state`**: the fields. Every field has a `default`; together they are where everything starts. Words:
  `values: [pending, paid]`. Numbers: `type: integer` with `min` and `max`. A `max` one above the limit
  lets a broken guard show.
- **`$actions`**: what a user or the system can do, in snake_case verbs. `when!` is when it can happen;
  `set` holds only the fields that change. Every formula reads the state before the action. No `when!`: always.
- **`$invariants`**: `holds!` is true in every state; `rule` is the behavior it checks, word for word.

## Formulas

- Read a field as `state.status`, never `status`. Equals is one `=`; not equal is `!=`.
- `and`, `or`, `not(…)`. "If A then B" is `not(A) or B`.
- Text in double quotes: `state.status = "paid"`. One of: `state.status in ["paid", "refunded"]`.
- Whole numbers only: no decimals, no `/`. Count money in cents. No `null`: use a value such as `none`.

## A status

```yaml
$state:
  status:  { default: pending, values: [pending, paid, refunded, cancelled] }
  charged: { default: false, about: Money was taken from the customer. }

$actions:
  pay:
    when!: state.status = "pending"
    set:
      status: paid
      charged: true
  refund:
    when!: state.status = "paid"
    set:
      status: refunded
  cancel:
    when!: state.status = "pending"
    set:
      status: cancelled

$invariants:
  cancelled_never_charged:
    rule: A cancelled order never took money.
    holds!: state.status != "cancelled" or not(state.charged)
```

An action has no parameters: write one per case that matters (`pay_in_full`, `pay_part`).
