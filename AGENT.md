# AGENT.md — Full-Stack Project Audit Playbook

> A reusable instruction set for an AI agent auditing **any** web/mobile application.
> Replace the placeholder project paths with the target repository before starting.
> The goal is not to find one bug: it is to make it hard for an attacker to break
> the site, steal money, corrupt data, or take over accounts — and to keep the
> codebase clean, fast and maintainable.

---

## 0. Rules of engagement

1. **Read before changing.** Map the architecture, models, routes, permissions,
   background jobs and third-party integrations before editing a single line.
2. **Never guess.** Every finding must cite the exact file and line. When a
   behaviour depends on configuration or a provider, check the actual config.
3. **Do not run against production.** Test against a local/dev database and mock
   every external payment, email and storage provider. Never print or log real
   secrets, tokens or customer data.
4. **Run the check suite after every batch of changes**, then report: what was
   found, why it matters, what changed, and how it was verified.
5. **Confirm destructive changes before applying them** (migrations, deleting
   data, rotating live keys).
6. Keep comments short: one short docstring on main classes/functions, no
   line-by-line narration.

---

## 1. Security audits (highest priority)

### 1.1 Authentication & session management
- Password hashing, reset token expiry & single-use, email verification,
  login lockout / rate limiting, session rotation on login and logout.
- Cookies: `HttpOnly`, `Secure`, `SameSite`, correct domain, no tokens in
  localStorage where XSS can read them.
- **Why it matters:** account takeover is the most common way attackers get to
  private data and paid features — and to a creator's payout balance.

### 1.2 Authorization & object-level access (IDOR)
- Every endpoint must check that the requesting user owns or is allowed to
  access each object (records, files, messages, invoices, admin actions).
- Check both REST views and WebSocket consumers — connect, subscribe and every
  event.
- **Why it matters:** a single missing ownership check lets any logged-in user
  read or mutate another user's data by changing an ID in the URL.

### 1.3 Input validation & upload security
- Validate content by magic bytes, not file extension or client Content-Type.
  Re-encode images to strip EXIF/comments/appended payloads; scan documents and
  videos for embedded scripts; enforce size caps that match the **actual**
  storage provider's limits.
- Never trust a client-supplied storage key or filename: namespace keys per
  user and per purpose, verify ownership on every signed URL / part / complete /
  abort call.
- **Why it matters:** renamed scripts, HTML polyglots and oversized files are
  how attackers plant XSS, exhaust storage budgets or crash the app with 500s.

### 1.4 XSS, CSP & output encoding
- Sanitize rich text on write (allow-list tags/attributes); avoid unsafe HTML
  sinks in the frontend; use a strict Content-Security-Policy with a hash or
  nonce and an explicit host allow-list for media/CDN.
- **Why it matters:** stored XSS in a comment, message or profile field runs in
  every viewer's session — including staff and buyers — and can steal cookies
  or trigger paid actions.

### 1.5 CSRF & trusted origins
- Enforce Origin/Referer checks on unsafe requests; align CORS and CSRF
  allow-lists; never combine `*` CORS with credentials.
- **Why it matters:** a malicious site can otherwise make a logged-in user
  change their email, create payments or delete content without consent.

### 1.6 Secrets, configuration & fail-closed guards
- All keys/tokens in env, none in code or client bundles; production refuses to
  start with debug mode, weak storage, missing DB, or wildcard CORS.
- Check dependency versions and known CVEs (`npm audit`, `pip-audit`, Bandit);
  distinguish dev-tool advisories from runtime ones before forcing major
  downgrades.
- **Why it matters:** leaked keys or permissive production defaults turn a
  small bug into a full compromise; failing closed prevents accidental
  misconfiguration from exposing data.

### 1.7 Rate limiting & abuse controls
- Throttle auth, uploads, comments, messages, checkouts, password reset and
  report creation; cap file counts and payload sizes; bound pagination.
- **Why it matters:** without limits, an attacker can drain email/SMS quotas,
  fill storage, spam users, or make payment endpoints unusable for real buyers.

---

## 2. Payment system audits (critical — attackers target money directly)

Treat the entire payment flow as adversarial: every amount, currency, status,
session ID and webhook is untrusted until verified with the provider.

### 2.1 Webhook authenticity & idempotency
- Verify the provider's signature on the **raw request body**, using a secret
  from env; reject invalid signatures and replayed events.
- Deduplicate events with a unique event ID and row locks; fulfillment must be
  idempotent when the same webhook arrives twice or out of order.
- **Why it matters:** an unsigned webhook endpoint lets anyone fake "payment
  succeeded" and unlock paid content for free; non-idempotent handling double
  credits wallets or enrolls users twice.

### 2.2 Price & amount integrity
- Derive the charge amount from server-side records (product/plan price),
  never from client-submitted amounts.
- Verify the session/intent with the provider via API before granting access;
  check `payment_status`, paid amount, currency, and that the session belongs
  to the requesting user.
- **Why it matters:** if the client can choose the price or skip verification,
  an attacker pays 1 cent for a premium subscription or confirms someone
  else's checkout.

### 2.3 Source of truth for fulfillment
- Only the signed webhook (or a verified provider API fetch) grants paid
  access — never the "success" redirect page, which the user controls.
- Handle every relevant event type: success, failure, refund, chargeback,
  subscription renewal/cancellation, disputes.
- **Why it matters:** the redirect URL is trivially forgeable; ignoring
  refund/reversal events leaves paid access active after money is returned.

### 2.4 Wallet, ledger & payouts
- Use atomic transactions and `SELECT FOR UPDATE` (or equivalent) on balances
  and payout rows; record every movement in an append-only ledger with unique
  references.
- Check minimum withdrawal, available balance, payout approval state, and
  recipient ownership; use idempotency keys when creating transfers.
- **Why it matters:** race conditions allow double withdrawals; missing
  approval checks let an attacker drain the platform's balance; ledger gaps
  make fraud impossible to investigate.

### 2.5 Provider errors & configuration
- Map provider capability/country errors to clear client messages instead of
  500/502; keep live vs test keys separate and warn on test keys in production.
- Never log full payment secrets or raw card data.
- **Why it matters:** raw 500s leak internals and confuse real buyers, while
  mixed live/test keys can cause lost revenue or false fulfillment.

---

## 3. Data integrity, privacy & compliance
- Migrations reproducible; no model/contract drift; DB constraints (unique,
  not-null, check) match the invariants enforced in code.
- Account deletion/anonymization actually removes personal data while keeping
  required financial records; exports only include the owner's data.
- Audit logs for staff actions; notification preferences respected.
- **Why it matters:** broken constraints corrupt billing and access; leaking
  deleted users' data or over-sharing exports creates legal and trust damage.

---

## 4. Realtime & background work
- WebSocket authentication and membership checks on connect **and** every
  event; per-recipient event construction so unread counts, block state and
  private data never leak to another recipient.
- Exactly one scheduler instance; idempotent tasks with bounded retries;
  dead-letter or logging for permanently failing jobs.
- **Why it matters:** sockets bypass standard request middleware, and a
  duplicated scheduler double-sends emails or publishes content twice.

---

## 5. Performance & reliability
- Check N+1 queries with query-count tests; use annotations/prefetch; paginate
  every list; bound unbounded queries.
- Media delivery through a CDN/object store with zero-egress strategy for
  high-bandwidth content; signed/expiring URLs for private media.
- Cache invalidation on commit; timeouts on all external calls; graceful
  degradation when a non-critical service is down.
- **Why it matters:** slow pages and unbounded queries turn traffic spikes into
  outages, and egress or retry storms silently inflate costs.

---

## 6. Frontend & mobile quality
- Loading placeholders match the real component layout (same shape, lines,
  sizes) with motion-safe shimmer; no layout shift when data arrives.
- Accessible controls (labels, keyboard nav, focus rings), responsive mobile
  layout using dynamic viewport height, no truncation of critical values such
  as balances.
- CSP allows only required hosts; no secrets in client bundles; consent-gated
  optional scripts (analytics/ads).
- **Why it matters:** mismatched skeletons and broken mobile layouts destroy
  trust; CSP gaps re-open the XSS holes closed on the backend.

---

## 7. Advanced platform audits (direct uploads, media, OAuth, push, migrations)

### 7.1 Direct-to-storage upload lifecycle
- Initiate, part signing, part listing, complete and abort endpoints must each
  re-check ownership of the object key and membership in the conversation/user
  namespace; reject path traversal (`..`, leading `/`) and unowned prefixes.
- Presigned URLs must expire quickly (seconds to minutes), be single-purpose,
  and never grant bucket-wide access.
- **Why it matters:** a predictable or unverified key lets an attacker overwrite
  another user's avatar, inject files into a victim's chat, or abuse storage
  quotas with unlimited aborted multipart sessions.

### 7.2 Private media delivery & CDN caching
- Paid, members-only and private media must be delivered via signed, expiring
  URLs; public caching (`Cache-Control: public`, CDN rules) must never cache
  private objects across users.
- Enforce a client-side media host allow-list and keep storage credentials out
  of the browser.
- **Why it matters:** a cached or public URL for a paid video is the same as
  giving the content away for free; signed URLs that never expire turn private
  media into permanent public links.

### 7.3 Provider abstraction & fallback integrity
- When switching storage, email or payment providers, verify that resource
  classification (image vs raw document), size caps, error-to-HTTP-status
  mapping, and URL generation keep working in both private and public modes.
- Regression-test both the happy path and provider rejection paths.
- **Why it matters:** a silent classification change turns ordinary documents
  into broken images (500s), and a removed cap lets oversized files crash
  uploads or inflate bills.

### 7.4 Social / OAuth account linking
- Never auto-merge an unverified provider email into an existing account.
- Disconnecting a social provider must require a usable password or another
  verified login method; rotating or revoking provider tokens must invalidate
  affected sessions.
- **Why it matters:** an attacker who controls an unverified email at a
  provider could otherwise take over an existing account simply by signing in
  with that provider.

### 7.5 Search, ordering & annotation injection
- Allow-list every `ordering`, `sort`, `filter` and `search` parameter that
  reaches the ORM or a query annotation; never interpolate raw user input
  into SQL, field names or dynamic expressions.
- Keep query-count regression tests for list endpoints and limit page sizes.
- **Why it matters:** unsanitized ordering/filter parameters can leak fields
  (including hashes or tokens via error messages), trigger expensive joins, or
  become SQL injection vectors.

### 7.6 Web Push / VAPID hygiene
- Delete stale push subscriptions on unsubscribe, 404/410 responses and account
  deletion; store only endpoint + keys, no sensitive payload data in push
  notifications; set a short TTL.
- **Why it matters:** unpruned subscriptions leak message metadata to devices
  the user no longer owns and waste delivery quota; sensitive text in a push
  payload is visible on a locked screen.

### 7.7 External webhooks beyond payments
- Apply the same raw-body signature verification and idempotency rules to
  every inbound provider callback (OAuth, delivery, messaging, billing), not
  only checkout webhooks.
- **Why it matters:** any unsigned callback is a back door that lets an
  attacker forge state transitions without credentials.

### 7.8 CSP, service worker & asset integrity
- Keep generated CSP hashes in sync with inline scripts; restrict
  `script-src`, `frame-src`, `connect-src` and `img-src` to known origins;
  version service-worker caches and provide stale-chunk recovery.
- **Why it matters:** a stale hash silently breaks the app, while overly broad
  CSP directives undo XSS protection.

### 7.9 Migrations, seeds & rollback safety
- `makemigrations --check` must report no drift; destructive migrations need a
  documented rollback; seed commands must refuse to run against production
  databases and must not create privileged accounts with default passwords.
- **Why it matters:** migration drift causes deploy failures, accidental seed
  execution on production pollutes real data, and weak seeded admin accounts
  are a common entry point.

---

## 8. How to report an audit

For each finding produce a row:

| Severity | Area | File:line | Finding | Why it matters (attacker/revenue impact) | Fix | Verification |
|---|---|---|---|---|---|---|

Severity guide: **Critical** = money or full account/system compromise;
**High** = data leak, unauthorized paid access, XSS; **Medium** = abuse,
reliability or privacy issues; **Low** = polish, maintainability, performance.

Fix in this order: critical payment/auth issues → high access/XSS issues →
data integrity → reliability/performance → UI polish. Re-run the full test
suite after each group and verify no new migration or contract drift appears.
