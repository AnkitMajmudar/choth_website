---
name: security
description: >
  Use this skill for anything touching authentication, authorization, form
  input, file uploads, sessions, rate limiting, or any code path that
  handles user-supplied data or money. Trigger this whenever generating or
  reviewing a controller, form request, API endpoint, file upload handler,
  or auth-related code — not just when the user says the word "security."
  These rules are non-negotiable defaults, not suggestions to weigh against
  convenience.
---

# Security Skill

## Core Rules (apply by default, every time — don't wait to be asked)

- **CSRF**: every state-changing request (POST/PUT/PATCH/DELETE) from a browser session goes through Laravel's CSRF protection. Never disable it for a route to work around a bug — fix the actual cause (usually a missing token in the request).
- **XSS**: never output unescaped user input into HTML. Blade's `{{ }}` escapes by default — never switch to `{!! !!}` for user-supplied content. If the frontend is React/Inertia, rely on React's default escaping and never use `dangerouslySetInnerHTML` on user content.
- **SQL Injection**: use Eloquent/query builder parameter binding always. Never interpolate raw user input into a `DB::raw()` or raw query string.
- **Mass Assignment**: every model that accepts user input needs an explicit `$fillable` (preferred) or deliberately scoped `$guarded`. Never `$guarded = []` on a model that's ever populated from request data.
- **Authorization**: every action that reads or mutates a specific record checks the requesting user is allowed to touch *that* record (ownership/role), not just that they're logged in. Use Policies (see `laravel` skill), not scattered `if` checks.
- **Authentication**: don't hand-roll auth flows — use Laravel's built-in guards/Sanctum/Breeze/Fortify (whichever is already in the repo, detected from `composer.json`) rather than inventing a custom session or token scheme.
- **Rate Limiting**: apply throttle middleware to login, registration, password reset, and any endpoint that could be abused (checkout attempts, coupon code guessing, search).
- **Password Rules**: hash with Laravel's default hasher, never store or log plaintext passwords, enforce a minimum complexity policy consistent with what's already configured in the repo.
- **Session Security**: session cookies `httpOnly` and `secure` in production, session data regenerated on login/logout to prevent fixation.
- **File Upload Validation**: validate MIME type AND extension (not just one), enforce a max size, store uploads outside the public web root or behind a controller that checks authorization before serving, and never trust the client-supplied filename for storage — generate one server-side.

## When Generating Code

- Every new form/endpoint that takes user input gets an explicit walk-through against the list above before it's considered done — treat this as part of "finished," not an optional follow-up pass.
- If a requirement would require weakening one of these (e.g. "just disable CSRF for this webhook"), don't silently comply — flag it and propose the correct alternative (e.g. signature verification for webhooks instead of disabling CSRF).

## Guardrails Specific to This Skill

- Never assume a payment gateway's security model — read its actual documentation for webhook signature verification, idempotency, and PCI-scope guidance rather than guessing.
- Don't invent compliance claims (PCI-DSS, GDPR, etc.) in documentation unless the user has confirmed the project actually meets them — that's a legal claim, not a coding convention.
- If existing code in the repo violates one of these rules, flag it rather than silently "fixing" security-sensitive code as a side effect of an unrelated change — security fixes deserve their own reviewed, deliberate change.
