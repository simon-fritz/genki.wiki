# Card Model & Spaced Repetition

This page describes how decks and cards are modeled, how ownership is enforced, and how reviews update a card’s schedule.

---

## Core concepts

### Deck (`Deck`)
A deck groups cards for a single user.

**Fields**
- `name`
- `description`
- `created_at`, `updated_at`

**Ownership**
- `user` (FK) → decks are fully isolated per user.

### Card (`Card`)
A card is a prompt/answer pair plus its spaced-repetition state.

**Fields**
- `prompt`, `answer` (or equivalent)
- `owner` (FK)
- `deck` (FK, optional)

**Notes**
- A card always belongs to a user (`owner`), even if it’s not assigned to a deck.

---

## Spaced repetition state (stored on each card)

- `due_at` (tz-aware): next time the card should be reviewed
- `interval` (days): current spacing interval
- `ease_factor` (float): drives interval growth
- `repetitions` (int): consecutive successful reviews
- `lapses` (int): number of failed reviews

---

## API behavior

### Study queue
`GET /api/cards/due/`  
Returns cards for the requester where `due_at <= now` (via `CardManager.due_for_user`).

### Reviewing a card
`POST /api/cards/{id}/review/` with a **rating 0–3**  
Applies a simplified SM-2 update:

**If rating < 2 (fail)**
- `repetitions = 0`
- `lapses += 1`
- `interval = 1`

**If rating ≥ 2 (pass)**
- `repetitions += 1`
- Interval rules:
  - 1st success → `interval = 1`
  - 2nd success → `interval = 3`
  - 3rd+ success → `interval = max(1, interval * ease_factor)`

**Ease factor**
- Adjusted using the SM-2 formula
- Floored at **1.3** to avoid collapse

**Scheduling**
- `due_at = now + interval days`
- Card is saved and returned.

---

## Why this design

- **Per-card state** keeps scheduling transparent and easy to debug (no extra scheduling tables or background jobs).
- **Ownership baked in** (deck + card) keeps multi-tenant isolation simple and avoids accidental global joins.
- **Simplified SM-2** is predictable and easy to tune while still grounded in a proven spacing approach.

---

## Diagram

> *(Insert draw.io diagram here: User ↔ Deck ↔ Card, plus Card scheduling fields + review flow)*
