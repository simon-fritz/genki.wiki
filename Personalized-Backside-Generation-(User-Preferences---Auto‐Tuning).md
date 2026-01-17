_This document explains how we store learning preferences, how they are used to build personalized prompts inside the LangGraph workflow, and how preferences can be updated explicitly (user edits) and implicitly (auto-tuning from revision and review ( low facotr ))._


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
* If auto_tune=false, weights will not be updated from revisions and reviews.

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

### 4. Revise backside

**POST** `/api/agents/flashcard/backside/revise/`
Auth: `Bearer <access_token>`

Body includes:
* `front`
* `deck_id`
* `previous_backside`
* `feedback`

The agent revises the backside using feedback (+ RAG if relevant) and then the system runs **weight tuning based on revision feedback**.

#Auto-Tuning (Implicit Preference Adjustment)
## A) Main tuning signal: `/revise`
When the user sends explicit feedback via `/revise`, we treat it as the strongest signal for style tuning.

1. Generate revised backside (existing revision flow)
2. Run a dedicated “tuning prompt”:
   * Inputs: front, previous_back, revised_back, user feedback, generation_meta
   * Output: JSON `{ weights_patch: {feature: delta}, reason }`
   * Only allowed features from `KNOWN_FEATURES`
   * Each delta constrained to `[-0.2, 0.2]`
3. Apply patch using `apply_weight_patch()`:
   * Clip final values to `[0..1]`
   * Save to `UserProfile.weights`

This means the model can say “user asked for shorter → increase `concise`”, “asked for more examples → increase `examples`”, etc.

## B) Reduced tuning signal: reviews

_**Where**_: accounts/services/preferences.py → update_profile_from_review(profile, rating, features_used, **weight=0.2**)

_**Trigger**_: in cards/views.py review endpoint
When a user reviews a card (rating 0..3), we:

   * read card.generation_meta.features_used
   * adjust UserProfile.weights **with a low influence**:
 
       * rating 3 (“easy”) increases weights for used features
       * rating 0 (“lapse”) decreases weights for used features

_**Effect**_: over time, the system learns which style features correlate with better outcomes for that user.Auto-Tuning (Implicit Preference Adjustment)

So:
> * ✅ /revise = intentional quality feedback (stronger)
> * ✅ review rating = weak background fine-tuning (smaller)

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
### Sequence Diagrams: Generate backside (LangGraph + RAG + personalization)
```mermaid
---
config:
  look: neo
  theme: redux-dark
---
sequenceDiagram
  autonumber
  actor U as User
  participant FE as Frontend
  participant API as Django API
  participant DB as DB
  participant LG as LangGraph
  participant RAG as search_deck_documents

  U->>FE: Writes front
  FE->>API: POST /api/agents/flashcard/backside/ {front, deck_id}
  API->>DB: Validate deck ownership
  API->>DB: Load UserProfile (prefs + weights)
  API->>LG: Invoke graph(state)
  LG->>RAG: similarity_search(query, filter deck_id)
  RAG-->>LG: doc chunks
  LG-->>API: {back, generation_meta(features_used, rag_used)}
  API-->>FE: 200 response
  FE->>API: POST /api/cards/ (store back + generation_meta)
  API->>DB: Save Card including generation_meta
```
### Sequence Diagrams: Revise backside (strong tuning signal)
```mermaid
---
config:
  look: neo
  theme: redux-dark
---
sequenceDiagram
  autonumber
  actor U as User
  participant FE as Frontend
  participant API as Django API
  participant LG as LangGraph
  participant TUNE as Weight Tuning Prompt
  participant DB as DB

  U->>FE: Sends feedback ("too long, add example")
  FE->>API: POST /api/agents/flashcard/backside/revise/ {front, deck_id, previous_backside, feedback}
  API->>LG: Invoke revision graph (seeds previous_back + feedback)
  LG-->>API: Revised {back, generation_meta}
  API->>TUNE: Suggest weights_patch using (feedback + previous + revised + generation_meta)
  TUNE-->>API: {weights_patch, reason}
  API->>DB: Apply patch to UserProfile.weights (clip 0..1)
  API-->>FE: 200 Revised backside
```

### Sequence Diagrams: Review (weak tuning signal)
```mermaid
---
config:
  look: neo
  theme: redux-dark
---
sequenceDiagram
  autonumber
  actor U as User
  participant FE as Frontend
  participant API as Django API
  participant DB as DB

  U->>FE: Rates card (0..3)
  FE->>API: POST /api/cards/{id}/review/ {"rating": r}
  API->>DB: Update SM-2 scheduling fields
  API->>DB: Read Card.generation_meta.features_used
  API->>DB: If auto_tune=true => update_profile_from_review(weight=0.2)
  API-->>FE: 200 Updated card
```

### Reference(Code)

* Model
    * `accounts/models.py` → `UserProfile` (stores `preferences` + `weights`)
    * `cards/models.py` → `Card.generation_meta` (stores `features_used`, `rag_used`, etc.)

* Preferences API
    * `accounts/views.py` → `preferences` (GET/PATCH + Swagger)

* Prompt builder
    * `agent/prompting.py` → `build_style_instructions(preferences, weights)` (creates `style_instructions` + `features_used`)

* Graph usage
    * `agent/llm_graph.py`
        * `context_builder_node`: loads `UserProfile` + builds `style_instructions` / `features_used`
        * `agent_node`: injects `style_instructions` into the system prompt (+ RAG-first rules)
        * `tool_node`: runs `search_deck_documents`; sets `rag_used` and attaches sources
        * `formatter_node`: returns strict JSON (includes `generation_meta`)

* Fine-tuning (Weights)
    * `accounts/services/preferences.py`
        * `update_profile_from_review(...)`: weak tuning from SRS reviews (scaled down via `weight=...`)
        * `apply_weight_patch(...)`: apply small deltas from `/revise` tuning prompt

    * `agent/views.py`
        * Revision tuning logic: 
             * `REVISION_WEIGHT_PROMPT`
             * `_suggest_revision_weight_patch(...)`
             * `_update_profile_from_revision(...)`
        * Called from: 
             * `FlashcardBacksideRevisionView.post()` (RAG revision endpoint)
             * `RapidFlashcardBacksideRevisionView.post()` (rapid revision endpoint)

    * `cards/views.py`
        * `review()` still calls `update_profile_from_review(...)` but with reduced impact (e.g. `weight=0.2`)
        * Tuning never blocks review if it fails

### Testing (Quick)

* Use Swagger UI: `/api/docs/`
* Login to get token, click Authorize, paste Bearer <token>
* Test:
   * `GET /api/auth/preferences/`
   * `PATCH /api/auth/preferences/`
   * `POST /api/agents/flashcard/backside/`
   * `POST /api/agents/flashcard/backside/revise/`
      ```json
      {
        "front": "Explain heaps",
        "deck_id": 12,
        "previous_backside": "<old back>",
        "feedback": "Too long, add a concrete example and keep it concise"
      }
      ```
      * Verify you get a revised `back`
      * Then Call
          * `GET /api/auth/preferences/`
      * Confirm `weights` changed (small deltas) based on feedback
   * `POST /api/cards/{id}/review/`
     ```json
      { "rating": 3 }
     ```
      * Verify SM-2 scheduling fields update (`due_at`, `interval`, `ease_factor`, etc.)
      * Optionally check `GET /api/auth/preferences/` to see that weights change is **small** (secondary signal)


This completes the feature: stored preferences → deterministic prompt personalization → generation metadata → **primary tuning** via `/revise` + optional low-impact tuning via reviews.