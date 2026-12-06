# Secure Build Baseline

The security, data-protection and architecture foundation every Leanscape / Essura web
application meets — FleetWiki, leanscape.io, Leanscape OS (app.leanscape.io) and anything
new. It is written so a build can pass a client's application intake review (for example
UNHCR ITS "New Application Intake": Security review, Data Protection Impact Assessment,
Architecture Review Board, Configuration Management) without rework.

The same file lives in every repository at `docs/security/BASELINE.md`. Change it in one
repository and copy it to the others in the same week; the version line below must match.

Version 1.0 — 4 Dec 2026. Owner: Reagan Pannell.

## How to use it

- **Agents (Claude Code, Lovable):** read this before building a feature that touches
  sign-in, roles, personal data, AI, storage, email, third-party services or hosting. A
  change that breaks a MUST is not finished. Where a MUST can't be met, say so in the PR and
  record it in the app's register (`docs/security/<app>-assessment.md`) as an accepted gap
  with an owner and date.
- **New application:** before the first user, create `docs/security/<app>-assessment.md`
  from the template at the end, and fill the client intake form from it.
- **Existing application:** keep the assessment current. Review it every quarter and
  whenever a section 2 or 4 item changes (new processor, new AI feature, new personal data).

Every app has a **register** (the assessment file) holding four lists that reviewers always
ask for: data inventory, processors (sub-processors), AI features, and accepted gaps.

---

## 1. Identity and access (Security review)

1.1 MUST: access changes are approved by the owner before they are written — sign-in methods,
    providers, redirect/site URLs, roles, new users, RLS that widens access, any bypass or dev
    login. Describe, stop, wait.
1.2 MUST: closed apps are invitation-only (`shouldCreateUser: false`, public sign-up off).
    Only admins create accounts.
1.3 MUST: one sign-in method per app, the strongest the audience can use: SSO (Entra ID /
    Google Workspace) where the client offers it, otherwise email one-time code. Passwords only
    if the owner has approved them, with leaked-password protection and a minimum of 12 chars.
1.4 MUST: privileged roles live in a roles table checked by `SECURITY DEFINER` helper
    functions (`has_role()` style) — never in `profiles`, `user_metadata` or the browser.
1.5 MUST: least privilege. Every role is listed in the register with who holds it; review the
    list quarterly and remove leavers within 5 working days of being told.
1.6 MUST: sign-in, sign-out and role changes are logged (who, when, what) and kept for the
    audit retention period (section 3).
1.7 SHOULD: OTP expiry ≤ 10 minutes, rate limits on sign-in and OTP sends, session lifetime
    appropriate to the data (≤ 12 h idle for client data).
1.8 MUST: users only ever see the app's own domain — auth emails, links, redirects and share
    links never use a lovable.app / preview / supabase.co URL.

## 2. Data protection (DPIA)

2.1 MUST: the register lists every table or bucket holding personal data: what fields, why
    (purpose), who can read it, how long it is kept. No new personal-data column ships
    without its row in the register.
2.2 MUST: collect the minimum. Optional fields are optional in the database too. Free-text
    boxes carry a hint not to enter personal or sensitive data about third parties.
2.3 MUST: every personal-data table has a retention period and a scheduled purge or
    anonymisation job (pg_cron), unless the register explains why not. Defaults:
    activity/presence logs 12 months, email send logs 6 months, audit trails of content
    changes 7 years (content, not people), feedback and survey answers 24 months or end of
    contract.
2.4 MUST: a person's data can be exported and deleted on request (subject access / erasure)
    by an admin, documented as a runbook in the register.
2.5 MUST: a public privacy notice is linked from the sign-in page and any public form, naming
    the controller, purposes, processors, retention and a contact.
2.6 MUST: no personal data of beneficiaries/refugees or other special-category data unless the
    client's DPIA explicitly covers it.
2.7 MUST: data is not copied out of the app into other tools or workspaces (AI chats, Drive,
    Airtable) unless the register lists that flow.
2.8 SHOULD: data stays in the region agreed with the client; record the hosting region of the
    database and each processor in the register.

## 3. Logging, audit and monitoring

3.1 MUST: content changes are versioned and restorable (snapshots) and attributable to a user.
3.2 MUST: admin actions that change access or data are written to an audit table that only
    admins can read and nobody can update or delete from the browser.
3.3 MUST: uptime and failed-email alerting goes to a named mailbox; incidents are written up
    (what, impact, fix, prevention) in the repository.
3.4 MUST NOT: log secrets, OTP codes, tokens or full request bodies with personal data.

## 4. AI features

4.1 MUST: every AI feature is listed in the register: purpose, provider and model, what data
    is sent, whether personal data can be included, and whether output is applied
    automatically or proposed for a human.
4.2 MUST: AI never changes live content, access or data on its own — it proposes; a person
    with the right role approves (propose-then-approve).
4.3 MUST: send the minimum: page/document content rather than user records; strip names and
    emails from prompts unless the feature needs them and the register says so.
4.4 MUST: AI calls run server-side (edge function) with the key in secrets; the AI reads only
    what the calling user may read (user-scoped client) unless it is a service job.
4.5 MUST: providers are used with no-training / no-retention settings where offered
    (`store: false`); the register records the provider's data terms.
4.6 MUST: users are told when they are talking to or reading AI output (labels on chat and on
    AI-drafted changes).
4.7 SHOULD: daily caps per feature to bound cost and abuse.

## 5. Application security

5.1 MUST: Row Level Security is enabled on every table in exposed schemas; no `USING (true)`
    for anon on anything but intentionally public data; insert-only public forms allow insert
    only.
5.2 MUST: every `SECURITY DEFINER` function sets `search_path` and checks the caller's role
    inside; `EXECUTE` is revoked from `anon` / `public` unless it is a deliberate public RPC.
5.3 MUST: every edge function authenticates its caller (user JWT, role check, or service-role
    / webhook signature check in a shared helper) before doing anything. A function with
    `verify_jwt = false` documents why in config.toml and verifies something else.
5.4 MUST: CORS allows only the app's own origins on functions that act for signed-in users.
5.5 MUST: user content is rendered through one sanitiser (no raw HTML, link URL allow-list);
    never `dangerouslySetInnerHTML` on untrusted content.
5.6 MUST: storage buckets are private unless the content is meant for the public; private
    files go out through short-lived signed URLs after an access check.
5.7 MUST: public endpoints (forms, webhooks, unsubscribe) validate input with a schema, cap
    size and rate-limit; public forms add a honeypot.
5.8 MUST: users can't choose who receives an email or what address it comes from.
5.9 MUST: security headers on the live domain: HSTS, `X-Content-Type-Options: nosniff`,
    `Referrer-Policy: strict-origin-when-cross-origin`, `frame-ancestors 'none'` (or
    X-Frame-Options DENY), `Permissions-Policy` denying unused features, and a
    Content-Security-Policy listing the app's real origins. Set them at the edge (Cloudflare /
    host) where possible; a `<meta>` CSP is the fallback.
5.10 SHOULD: embed third-party media in privacy mode (youtube-nocookie.com, Vimeo `dnt=1`) and
     self-host fonts, so visitors' IPs are not sent to third parties by default.

## 6. Secrets and configuration management

6.1 MUST: no secrets in the repository, the browser bundle or logs. Only the publishable
    (anon) key is in the frontend. Secrets live in the platform's secret store.
6.2 MUST: every secret is listed (name, purpose, owner, rotation) in the register; rotate on a
    leaver with access, on suspected exposure, and at least yearly for high-value keys.
6.3 MUST: all changes go through Git; schema changes are migration files; nothing is changed
    in production by hand without a migration or a recorded `ops.*` backup first.
6.4 MUST: the three releases (migrations, functions, frontend) each need the owner's go-ahead;
    schema changes stay compatible with the currently published frontend.
6.5 MUST: retired features are fully removed: functions undeployed, secrets deleted,
    processors removed from the register.

## 7. Dependencies and supply chain

7.1 MUST: `npm audit --omit=dev` has no high/critical issues in production dependencies, or the
    register records why it is accepted. Check monthly and before each client review.
7.2 SHOULD: pin edge-function imports to exact versions (`npm:pkg@x.y.z`, `esm.sh/pkg@x.y.z`).
7.3 MUST: a new third-party service (SaaS, API, embed, CDN, font) is added to the processor list
    before it ships.

## 8. Resilience

8.1 MUST: the register records the backup arrangement (provider backups, point-in-time
    recovery, retention) and how to restore; test a restore once a year.
8.2 MUST: a content export the client can keep exists (handover archive) so the client is never
    locked in.
8.3 SHOULD: a documented support model: who fixes what, response times, and how users report
    problems.

## 9. Release checklist (every PR)

- [ ] Typecheck, tests and build pass.
- [ ] New tables: RLS on, policies least-privilege, personal data added to the register.
- [ ] New `SECURITY DEFINER` function: `search_path` set, role checked, grants reviewed.
- [ ] New edge function: caller verified, CORS restricted, secrets via env.
- [ ] New third party or AI feature: added to the register.
- [ ] No access change without the owner's written approval in the PR.
- [ ] No secrets, personal data or client content in the diff, logs or screenshots.

---

## Template: `docs/security/<app>-assessment.md`

```
# <App> — security and data protection register
Last reviewed: <date> by <name>. Baseline version: 1.0.

## Summary for the intake form
Name, purpose, users (internal/external, how many), hosting and type, architecture,
AI (yes/no), personal data (yes/no), life-cycle stage, criticality, business owner,
technical focal point, support model, costs.

## Data inventory      table | fields | purpose | who reads | retention | purge job
## Processors          service | role | data sent | region | terms / DPA
## AI features         feature | provider/model | data sent | personal data? | human approval?
## Roles and holders   role | what it allows | holders
## Secrets             name | purpose | rotation
## Baseline status     control | status (met / partly / gap) | note
## Accepted gaps       gap | why | owner | review date
## Runbooks            subject access & erasure, leaver removal, incident, restore
```
