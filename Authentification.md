**Authentication Setup**

- **What we use**: Stateless JWT auth via `rest_framework_simplejwt` (Bearer tokens). Default Django `User` model; no custom user tables. DRF views live in `accounts` with OpenAPI docs from `drf_yasg`.
- **Why this fits**: Matches API-first backend plus SPA/mobile-friendly client—no server-side sessions or CSRF coupling. Works with DRF’s `DEFAULT_AUTHENTICATION_CLASSES` set to JWT; minimal infra (just secret-signing with `SECRET_KEY` from env). Token rotation/blacklisting built into SimpleJWT gives enough revocation without standing up OAuth.
- **Libraries chosen**: `rest_framework_simplejwt` for mature JWT handling (rotation, blacklist, configurable lifetimes), DRF for view/serializer plumbing, `drf_yasg` to surface the Bearer scheme in docs.
- **High-level flow**: 
  - `POST /api/auth/register/` creates a `User` after password validation.
  - `POST /api/auth/login/` accepts username or email + password, issues access (2h) and refresh (1d) tokens; payload also returns basic user info.
  - Authenticated calls send `Authorization: Bearer <access>`.
  - `POST /api/auth/refresh/` rotates refresh + access (blacklisting old refresh).
  - `GET /api/auth/user/` returns the current user (requires valid access).
- **Identity storage/checks**: JWT carries `user_id`; DRF’s `JWTAuthentication` sets `request.user`. No cookies/sessions are relied on for API auth; per-view permissions enforce `IsAuthenticated` where needed (e.g., decks/cards/agents).
- **Security considerations**: Keep `DJANGO_SECRET_KEY` and JWT signing key in env files (not in repo). Access tokens are short-lived; refresh rotation is on with blacklist enabled. Clients must store tokens securely (e.g., not in plain local storage if XSS risk). HTTPS is assumed to protect Authorization headers. No password reuse on login responses; only tokens + minimal user profile are returned.