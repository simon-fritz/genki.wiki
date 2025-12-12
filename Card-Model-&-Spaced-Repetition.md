This page describes how decks and cards are modeled, how ownership is enforced, and how reviews update a card’s schedule.

---

## Core concepts

### Simplified:
<p align="center">
  <img
    src="https://github.com/user-attachments/assets/b7c38a64-9218-4734-b97a-66a6f205eb3b"
    alt="Objects diagram"
    width="500"
  />
</p>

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
- `deck` (FK)

---

## Spaced repetition state (stored on each card)

- `due_at` (tz-aware): next time the card should be reviewed
- `interval` (days): current spacing interval
- `ease_factor` (float): drives interval growth
- `repetitions` (int): consecutive successful reviews
- `lapses` (int): number of failed reviews

---

### Endpoints for Decks and Cards (CRUD-style)

#### Decks
- `GET /api/decks/` — list your decks
- `POST /api/decks/` — create a new deck
- `GET /api/decks/{id}/` — get one deck
- `PATCH /api/decks/{id}/` — update a deck (partial update)
- `DELETE /api/decks/{id}/` — delete a deck

#### Cards
- `GET /api/cards/` — list your cards (optionally filter by `deck_id`)
- `POST /api/cards/` — create a new card
- `GET /api/cards/{id}/` — get one card
- `PATCH /api/cards/{id}/` — update a card (partial update)
- `DELETE /api/cards/{id}/` — delete a card
- `GET /api/cards/due/` — study queue (cards where `due_at <= now`)
- `POST /api/cards/{id}/review/` — submit a review rating (0–3)

## Spaced repetition algorithm

This uses a simplified SM-2: when you review a card you send a rating from 0–3; ratings 0–1 count as a fail, which resets `repetitions` to 0, increments `lapses`, and sets `interval` to 1 day, while ratings 2–3 count as a pass, which increments `repetitions` and sets the next `interval` to 1 day on the first success, 3 days on the second, and on the third+ success scales the interval by the card’s `ease_factor` (computed via the SM-2 adjustment formula but floored at 1.3); finally the card is scheduled by setting `due_at = now + interval days`, saved, and returned.

### Spaced repetition endpoints

** Study queue **
`GET /api/cards/due/`  
Returns cards for the requester where `due_at <= now`.

** Reviewing a card **
`POST /api/cards/{id}/review/` with a **rating 0–3**  
Applies a simplified SM-2 update:

### Calculations for spaced repetition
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
