# Phase 11 — Multi-User & Auth: Isolating Users, Granting Access, Securing Deployments

**Difficulty:** Senior | **Time:** ~3 hours | **Goal:** Understand how DeepTutor switches from single-user to multi-user mode, how workspace isolation and access control work, and what a real multi-user deployment requires.

---

## 1. The Core Switch: AUTH_ENABLED

DeepTutor ships in single-user mode by default. The entire authentication and isolation system is gated behind one environment variable:

```
AUTH_ENABLED=false   ← default
AUTH_ENABLED=true    ← multi-user mode
```

What changes when you flip the flag:

| Behaviour | AUTH_ENABLED=false | AUTH_ENABLED=true |
|---|---|---|
| Login required | No | Yes (JWT) |
| CORS | Open (any origin) | Must set CORS_ORIGIN |
| Workspace | `data/user/` (shared) | `data/users/{user_id}/` |
| Access control | None | grants.py rules apply |
| Identity | Anonymous | JWT-derived user_id |
| Audit logging | Off | On |

This means the default setup is intentionally permissive — good for a laptop install, bad for production with multiple real users.

---

## 2. CORS Rules (v1.3.10 Fix)

This was a breaking change in v1.3.10. Understanding it prevents hours of debugging.

### AUTH_ENABLED=false

No CORS configuration is needed or applied. The backend accepts requests from any HTTP or HTTPS browser origin. This is intentional for single-user local setups.

### AUTH_ENABLED=true

CORS is **strict**. You must explicitly declare which frontend origins are allowed. The backend reads from either variable:

```bash
# Single origin
CORS_ORIGIN=https://app.example.com

# Multiple origins — comma-separated
CORS_ORIGINS=https://app.example.com,https://staging.example.com

# Multiple origins — newline-separated (also works)
CORS_ORIGINS="https://app.example.com
https://staging.example.com"
```

What happens if you forget:

```
Browser → POST /api/v1/chat
         ← 200 OK (server responds)
Browser blocks response (CORS header missing)
Console: "Access to fetch has been blocked by CORS policy"
```

The server returns 200 but the browser silently drops the response. This looks like a backend crash from the frontend's perspective. **Always set CORS_ORIGIN when AUTH_ENABLED=true.**

---

## 3. Per-User Workspace Isolation

Every user gets a completely separate directory tree. No user can read another user's files through normal DeepTutor operations.

### Directory Layout

```
data/
  user/                          ← default fallback (AUTH_ENABLED=false)
    knowledge_bases/
    co-writer/
      documents/
    notebooks/
    skills/
    memory/
      SUMMARY.md
      PROFILE.md

  users/
    alice_abc123/                ← AUTH_ENABLED=true, user alice
      knowledge_bases/
      co-writer/
        documents/
      notebooks/
      skills/
      memory/
        SUMMARY.md
        PROFILE.md

    bob_def456/                  ← AUTH_ENABLED=true, user bob
      knowledge_bases/
      co-writer/
        documents/
      notebooks/
      skills/
      memory/
        SUMMARY.md
        PROFILE.md
```

### Path Resolution

`deeptutor/services/path_service.py` is the single source of truth for resolving any workspace path.

```python
# Simplified illustration — actual file: deeptutor/services/path_service.py
class PathService:
    def workspace_root(self, user_id: str | None) -> Path:
        if user_id and AUTH_ENABLED:
            return DATA_DIR / "users" / user_id
        return DATA_DIR / "user"        # single-user fallback

    def knowledge_base_dir(self, kb_name: str, user_id: str | None) -> Path:
        return self.workspace_root(user_id) / "knowledge_bases" / kb_name
```

Every service that touches the filesystem goes through `PathService`. You never hardcode `data/user/` in a service.

### The multi-user context

`deeptutor/multi_user/context.py` holds the active user identity for the current request. It is set during JWT validation and read by `PathService` and the access control layer.

```
Incoming request
     │
     ▼
JWT middleware
     │ extracts user_id from token
     ▼
multi_user/context.py → sets current user
     │
     ▼
PathService.workspace_root()
     │ reads current user
     ▼
Correct user directory
```

---

## 4. Access Control: The Grants System

Users in multi-user mode do not automatically have access to all resources. An admin grants access explicitly.

### What Can Be Granted

`deeptutor/multi_user/grants.py`

| Resource Type | Controlled By | Resolver |
|---|---|---|
| Knowledge bases | grants.py | knowledge_access.py |
| LLM / embedding models | grants.py | model_access.py |
| Skills | grants.py | skill_access.py |

### How It Works

```
Admin action: grant user alice access to KB "physics-2024"
                    │
                    ▼
              grants.py writes grant record
                    │
                    ▼
User alice sends a chat message referencing "physics-2024"
                    │
                    ▼
knowledge_access.py checks: does alice have a grant for this KB?
                    │
                    ├── YES → resolve real path, search proceeds
                    └── NO  → access denied, error returned
```

### The Three Resolver Files

**`deeptutor/multi_user/knowledge_access.py`**
Resolves which KBs the requesting user can see and search. Called before any RAG operation in multi-user mode.

**`deeptutor/multi_user/model_access.py`**
Resolves which LLM and embedding models the user is allowed to use. Prevents a restricted user from switching to an expensive model.

**`deeptutor/multi_user/skill_access.py`**
Resolves which skills the user can activate. An admin can restrict certain capabilities (e.g., web search, code execution) to specific users.

### Who Configures Grants

Only a user with admin role can modify grants. There is no self-service grant elevation — a non-admin calling a grant endpoint gets a 403.

---

## 5. Identity and JWT

`deeptutor/multi_user/identity.py`

JWT tokens are validated on every authenticated request. The identity module extracts the user_id and attaches it to the request context.

```python
# Simplified illustration — actual file: deeptutor/multi_user/identity.py
async def extract_identity(token: str) -> UserIdentity:
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    return UserIdentity(
        user_id=payload["sub"],
        email=payload.get("email"),
        is_admin=payload.get("is_admin", False),
    )
```

The token is expected in the `Authorization: Bearer <token>` header.

### User and Role Dataclasses

`deeptutor/multi_user/models.py`

```python
@dataclass
class UserIdentity:
    user_id: str
    email: str | None
    is_admin: bool

@dataclass
class Grant:
    user_id: str
    resource_type: str   # "kb" | "model" | "skill"
    resource_id: str
    granted_by: str
    granted_at: datetime
```

There is no "role" concept stored in PocketBase — which matters for the warning in section 9.

---

## 6. Audit Logging

`deeptutor/multi_user/audit.py`

Every admin action that modifies grants is logged. This gives you a tamper-evident record of who granted what to whom and when.

```
Admin grants alice access to KB "physics-2024"
                    │
                    ▼
audit.py writes:
  {
    "action": "grant_kb_access",
    "target_user": "alice_abc123",
    "resource": "physics-2024",
    "performed_by": "admin_xyz",
    "timestamp": "2026-05-20T09:14:22Z"
  }
```

Audit records are append-only. The audit log path is inside the admin workspace, not inside the target user's workspace.

Audit logging is only active when `AUTH_ENABLED=true`. In single-user mode the function is a no-op.

---

## 7. DISABLE_SSL_VERIFY

This flag disables TLS certificate verification for all outbound HTTP calls from DeepTutor to external LLM endpoints. It exists to support self-signed certificates in internal dev/test environments.

```bash
DISABLE_SSL_VERIFY=true   # dev/test only
```

### Which Clients It Affects

When enabled, every SDK client that makes outbound requests shares a single `httpx.AsyncClient(verify=False)`:

- OpenAI SDK client
- Azure OpenAI client
- Executor service client
- TutorBot client
- Embedding SDK client

All five receive the same patched client. You do not need to configure each one individually.

### When It Is Blocked

```
ENVIRONMENT=production → DISABLE_SSL_VERIFY=true is silently ignored
                         (or raises a startup error, depending on version)

ENVIRONMENT=development → DISABLE_SSL_VERIFY=true is respected
ENVIRONMENT=dev         → respected
ENVIRONMENT=test        → respected
```

Never deploy to production with `DISABLE_SSL_VERIFY=true`. Even if you set it, the production guard blocks it. This is by design — exposing a live system to MITM attacks because a developer left a flag set is a common class of security regression.

---

## 8. ENVIRONMENT Variable

```bash
ENVIRONMENT=development   ← default
ENVIRONMENT=production
```

What changes:

| Behaviour | development | production |
|---|---|---|
| DISABLE_SSL_VERIFY respected | Yes | No (blocked) |
| Error responses | Full stack trace | Sanitized message |
| Debug endpoints | May be active | Disabled |
| Startup strictness | Lenient | Strict (missing config = hard error) |

In production mode, a missing required config (such as `CORS_ORIGINS` when `AUTH_ENABLED=true`) causes a hard startup failure rather than a runtime error. This surfaces misconfiguration at deploy time, not at the first user request.

---

## 9. PocketBase Warning: Not Multi-User Safe

PocketBase is used in DeepTutor for certain data storage needs. However, there is a critical limitation:

**PocketBase does not have a `role` field in its user model.**

This means:
- You cannot store admin vs. non-admin status in PocketBase user records
- You cannot use PocketBase's built-in access rules to enforce DeepTutor's grant system
- If you route multi-user logic through PocketBase, you lose role enforcement silently

The grant and role system lives entirely in `deeptutor/multi_user/`. PocketBase is used only for data that does not require role-aware access control. If you integrate a new feature that needs per-user access control, implement it through `grants.py` — not through PocketBase record rules.

---

## 10. Deployment Checklist

For a real multi-user deployment, set every item in this list before going live.

```
Required env vars for multi-user production:
┌─────────────────────────────────────────────────────────────────┐
│  AUTH_ENABLED=true                                              │
│  ENVIRONMENT=production                                         │
│  CORS_ORIGIN=https://your-frontend-domain.com                   │
│    (or CORS_ORIGINS for multiple origins)                       │
│  JWT_SECRET=<long random string, never commit to git>           │
│                                                                 │
│  Verify these are NOT set (or set to false):                    │
│  DISABLE_SSL_VERIFY=false  (or leave unset)                     │
└─────────────────────────────────────────────────────────────────┘
```

Step-by-step verification:

1. Start the backend with the above env vars
2. Open the browser console and attempt login — confirm no CORS errors
3. Log in as a regular user — confirm you cannot access another user's KBs
4. Log in as admin — grant the regular user access to one KB
5. Log back in as the regular user — confirm that KB is now accessible
6. Check the audit log for the grant record
7. Attempt to set `DISABLE_SSL_VERIFY=true` in the env — confirm the production guard blocks it
8. Attempt to hit a grant endpoint as a non-admin — confirm 403

---

## 11. Exercises

### Exercise 1: Enable AUTH_ENABLED=true

1. Stop the backend.
2. Set `AUTH_ENABLED=true` in your `.env`.
3. Start the backend.
4. Open the browser and send a chat message — confirm you get an auth error.

### Exercise 2: Add a Second User

1. Use the admin endpoint to create a second user account (refer to `deeptutor/multi_user/router.py` for the route).
2. Confirm that `data/users/{new_user_id}/` is created on first login.
3. Log in as the new user and verify the workspace directory is separate from the first user's.

### Exercise 3: Grant KB Access

1. As admin, create a KB in your own workspace.
2. Confirm the new user cannot see or search that KB.
3. Use the grants endpoint to grant the new user access to that KB.
4. Log in as the new user and confirm the KB is now accessible.
5. Open the audit log and find the grant record.

### Exercise 4: Reproduce and Fix the CORS Error

1. Set `AUTH_ENABLED=true` but do NOT set `CORS_ORIGIN`.
2. Open the browser, open DevTools → Network tab, and attempt a login.
3. Observe the CORS error in the console.
4. Set `CORS_ORIGIN=http://localhost:3000` (or wherever your frontend runs).
5. Restart the backend and confirm the CORS error is gone.

### Exercise 5: Verify the Production SSL Guard

1. Set `ENVIRONMENT=production` and `DISABLE_SSL_VERIFY=true`.
2. Start the backend (or watch startup logs).
3. Confirm the flag is blocked and SSL verification is still active.

---

## What's Next

**Phase 12** — Background Jobs & Task Queue: how long-running operations (KB indexing, batch exports, scheduled reports) are handled without blocking the request loop.

---

*Phase 11 of 14 · Option 4 Beginner→Senior Plan*
