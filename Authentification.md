# Authentication (JWT)

We use **stateless Bearer-token authentication** with **Django REST Framework** + **SimpleJWT**.

- No Django sessions
- No auth cookies
- No CSRF coupling for API calls
- Uses the default Django `User` model (no custom user tables)

<p align="center">
  <img src="https://github.com/user-attachments/assets/997cea6c-cac8-48d7-9134-ee48ef784292"
       alt="JWT drawio"
       width="700" />
</p>

---


## Quick start (for client devs)

### Tokens
Login returns two tokens:

- **Access token** (lifetime: **2 hours**) → send on every authenticated request
- **Refresh token** (lifetime: **1 day**) → used to obtain a new access token when access expires

### Header format

```http
Authorization: Bearer <access_token>
```

### When access expires
1. Call **refresh** with your refresh token
2. Store the **new refresh token** (rotation!)
3. Retry the original request with the new access token

---

## Endpoints

| Method | Path | Auth required | Purpose |
|---|---|---:|---|
| POST | `/api/auth/register/` | No | Create a user (password validated) |
| POST | `/api/auth/login/` | No | Login with **username or email** + password → returns tokens + basic user info |
| POST | `/api/auth/refresh/` | No | Rotate refresh token + issue new access token (old refresh is blacklisted) |
| GET | `/api/auth/user/` | Yes | Return the current user (requires valid access token) |
