_This document explains how we store learning preferences, how they are used to build personalized prompts inside the LangGraph workflow, and how preferences can be updated explicitly (user edits) and implicitly (auto-tuning from review ratings)._


# Overview
We personalize the GenAI “backside” (answer) with two layers:
1. **Explicit preferences** (user-controlled)
* e.g., verbosity, structure, examples, analogies, language, step-by-step
2. **Implicit tuning weights** (system-controlled, optional)
* numeric weights (0..1) adjusted over time based on review outcomes
* helps the system learn what style works best for the user

**Key idea**: the LLM prompt is built deterministically from known preference keys to avoid “random prompt drift”.

# Data Model

## UserProfile (stores personalization)
* `preferences` (JSON): user settings
* `weights` (JSON): auto-tuned feature weights
* `generations`, `reviews`: counters

## Card.generation_meta (stores what was used for a generated answer)
* `prompt_version`: version string
* `features_used`: list of style features applied (e.g. ["examples", "step_by_step"])
* `rag_used`: bool
* `sources`: optional list (currently empty)

```mermaid
---
config:
  look: neo
  theme: redux-dark
---
classDiagram
  class User {
    +id: int
    +username: str
    +email: str
  }

  class UserProfile {
    +id: int
    +preferences: JSON
    +weights: JSON
    +generations: int
    +reviews: int
    +created_at: datetime
    +updated_at: datetime
  }

  class Deck {
    +id: int
    +name: str
    +description: text
    +created_at: datetime
    +updated_at: datetime
  }

  class Card {
    +id: int
    +front: text
    +back: text
    +generation_meta: JSON
    +due_at: datetime
    +interval: int
    +ease_factor: float
    +repetitions: int
    +lapses: int
  }

  User "1" --> "1" UserProfile : has
  User "1" --> "many" Deck : owns
  User "1" --> "many" Card : owns
  Deck "1" --> "many" Card : contains
```

# Preferences & Weights

## Core preference keys (examples)
* `verbosity`: concise | balanced | detailed
* `structure`: sections | bullets | paragraph
* `include_examples`: boolean
* `examples_per_answer`: int
* `include_analogies`: boolean
* `analogy_domain`: coding | everyday | math
* `step_by_step`: boolean
* `socratic_mode`: boolean
* `include_mnemonic`: boolean
* `quiz_at_end`: boolean
* `language`: en | fr | ...
* `difficulty`: auto | beginner | intermediate | advanced
* `auto_tune`: boolean (enables implicit tuning)

## Weight keys (0..1)
* `examples`, `analogies`, `step_by_step`, `mnemonic`, `quiz`, `visual`, `concise`

### How they interact
* Preferences explicitly turn features ON/OFF.
* Weights can “nudge” features ON if the weight is high (e.g. analogies >= 0.55).
* If auto_tune=false, weights will not be updated from reviews.

# Prompt Construction (Deterministic)

_**Where**_: `agent/prompting.py` → `build_style_instructions(preferences, weights)`

**_What it produces_**
* `style_instructions`: a text block added to the system prompt
* `features_used`: list of applied style features (saved to `generation_meta`)

_**Why deterministic**_
* Prevents the model from inventing prompt rules
* Keeps personalization consistent and testable

**Example output of `style_instructions` (conceptual):**
* Language: en
* Keep it balanced (~150–220 words)
* Structure: Definition → Key points → Example → Pitfalls
*Include 1 example
* Include step-by-step if process
* End with 1 self-check question (if enabled)

# LangGraph Workflow (How Preferences Are Used)
**Entry flow (high level)**:

1. `context_builder`

> * loads UserProfile (preferences + weights)
> * builds style_instructions + features_used
> * loads deck context (deck name)
> * initializes generation_meta (prompt_version, features_used, rag_used=false)

2. `guardrail`
> * safety check on the card front text

3. `agent` (ReAct)
> * system prompt includes:
   >    * deck context
   >    * style_instructions
   >    * strict RAG rules: always call search_deck_documents first

4. `tools`
> * executes search_deck_documents (scoped by deck_id) and/or web tool
> * if deck docs return content, sets generation_meta.rag_used = true

5. `generator`
>* extracts final answer text

6. `critic` (reflection loop)
 >* checks if answer matches the style instructions
 >* can request refinement (up to max loop)

7. `formatter`
    >* returns strict JSON: `front`, `back`, `tags`, `generation_meta`

# API Endpoints (Swagger-enabled)

All endpoints below appear in Swagger UI and can be tested there.

1. ***Get current preferences***

**GET** `/api/auth/preferences/`
Auth: `Bearer <access_token>`

**Response (200)**

```json
{
  "preferences": { "...": "..." },
  "weights": { "...": 0.5 },
  "generations": 10,
  "reviews": 42,
  "updated_at": "2025-..."
}
```

2. ***Update preferences / weights***

**PATCH** `/api/auth/preferences/`
Auth: `Bearer <access_token>`

**Request example**

```json
{
  "preferences": {
    "verbosity": "concise",
    "include_analogies": true,
    "analogy_domain": "coding"
  },
  "weights": {
    "analogies": 0.8
  }
}
```
**Response (200)** returns the updated profile.

### 3. Generate backside (RAG + personalization)
**POST** `/api/agents/flashcard/backside/`
Auth: `Bearer <access_token>`

**Request**
```json
{ "front": "What is a binary heap?", "deck_id": 12 }
```

**Response (200)**
```json
{
  "front": "What is a binary heap?",
  "back": "…personalized answer…",
  "tags": [],
  "generation_meta": {
    "prompt_version": "v1",
    "features_used": ["examples", "step_by_step"],
    "rag_used": true,
    "sources": []
  }
}
```

**Notes**
* The endpoint validates deck ownership (deck must belong to the authenticated user).
* The frontend should store generation_meta when creating the card.

#Auto-Tuning (Implicit Preference Adjustment)
_**Where**_: accounts/services/preferences.py → update_profile_from_review(profile, rating, features_used)

_**Trigger**_: in cards/views.py review endpoint
When a user reviews a card (rating 0..3), we:

   * read card.generation_meta.features_used
   * adjust UserProfile.weights:
 
       * rating 3 (“easy”) increases weights for used features
       * rating 0 (“lapse”) decreases weights for used features

_**Effect**_: over time, the system learns which style features correlate with better outcomes for that user.Auto-Tuning (Implicit Preference Adjustment)

### Sequence Diagram: Set & Update Preferences

```mermaid
---
config:
  look: neo
  theme: redux-dark
---
sequenceDiagram
  actor U as User
  participant FE as Frontend
  participant API as Django API
  participant DB as DB (UserProfile)

  U->>FE: Opens Preferences UI
  FE->>API: GET /api/auth/preferences/ (Bearer token)
  API->>DB: Load or create UserProfile
  DB-->>API: preferences + weights
  API-->>FE: 200 Profile JSON
  FE-->>U: Display current settings

  U->>FE: Changes verbosity / toggles analogies
  FE->>API: PATCH /api/auth/preferences/ {preferences, weights}
  API->>DB: Validate keys & update JSON fields
  DB-->>API: Updated profile
  API-->>FE: 200 Updated profile
  FE-->>U: Confirmation + updated UI
```
### Sequence Diagram: Generation + Review Tuning (end-to-end)
```mermaid
---
config:
  look: neo
  theme: redux-dark
---
sequenceDiagram
  actor U as User
  participant FE as Frontend
  participant API as Django API
  participant LG as LangGraph (agent)
  participant DB as DB (Deck/UserProfile/Card)

  U->>FE: Enters front text
  FE->>API: POST /api/agents/flashcard/backside/ {front, deck_id}
  API->>DB: Validate deck ownership + load UserProfile
  API->>LG: Invoke graph with state(front, deck_id, prefs, weights)
  LG-->>API: {back, generation_meta}
  API-->>FE: 200 response

  FE->>API: POST /api/cards/ (store back + generation_meta)
  API->>DB: Save Card with generation_meta

  U->>FE: Reviews card (rating 0..3)
  FE->>API: POST /api/cards/{id}/review/ {rating}
  API->>DB: Update SM-2 scheduling
  API->>DB: Update UserProfile.weights using features_used (if auto_tune=true)
  API-->>FE: 200 updated card
```
### Reference(Code)

* Model
    * `accounts/models.py` → `UserProfile`
    * `cards/models.py` → `Card.generation_meta`
* Preferences API
    * `accounts/views.py` → `preferences` (GET/PATCH + Swagger)
*Prompt builder
    * `agent/prompting.py` → `build_style_instructions`
* Graph usage
    * `agent/llm_graph.py`
        * `context_builder_node`: loads profile + builds style instructions
        * `agent_node`: injects style instructions into system prompt
        * `tool_node`: sets r`ag_used` when docs are found
        * `formatter_node`: returns strict JSON (includes generation_meta)
* Auto-tune
    * `accounts/services/preferences.py` → weight update logic
    * `cards/views.py` → inside `review()` triggers tuning

### Testing (Quick)

* Use Swagger UI: `/api/docs/`
* Login to get token, click Authorize, paste Bearer <token>
* Test:
   * `GET /api/auth/preferences/`
   * `PATCH /api/auth/preferences/`
   * `POST /api/agents/flashcard/backside/`

This completes the feature: stored preferences → deterministic prompt personalization → logged generation metadata → optional auto-tuning through reviews.