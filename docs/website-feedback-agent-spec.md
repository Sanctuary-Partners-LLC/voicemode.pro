# VoiceMode Website Feedback & Help Agent — Build Spec

**Status:** Draft for review
**Owner:** TJ Grossman
**Last updated:** 2026-06-16
**Scope:** Design/spec only. No application code in this document.

---

## 1. Summary

VoiceMode is a private, on-device Mac voice-dictation app ($50 one-time; on-device
Whisper + a local LLM; **"nothing leaves your Mac"** is the brand promise). The
desktop app must stay **network-silent** to preserve that promise.

This spec defines a **website-based** feedback and help experience that does the
AI/credit-spending work **server-side on the web**, never in the app. The key
architectural move: when a user wants help or wants to leave feedback, the app
**hands off to the website** in the user's default browser. The user is now
voluntarily on a website — a normal networked context — so server-side AI does
not violate the app's on-device privacy constraint. The app itself sends nothing.

The site offers two tiers:

1. **Public plain feedback form** — no AI, free to serve, open to anyone.
2. **License-gated AI agent** — product Q&A grounded in a knowledge base, plus a
   bounded feedback interrogation. A **paying-customer perk**, gated on a valid
   license.

This is phased: a minimal handoff + plain form ships for launch (Phase 1); the
gated AI agent and its full security stack come next (Phase 2); an in-browser
"try without install" on-device demo is a separate post-launch effort (Phase 3).

---

## 2. Architectural principles (non-negotiable)

1. **The app is network-silent.** It never calls an LLM, never phones home, never
   transmits user content. Its only outbound action for this feature is to open a
   URL in the default browser. This preserves "nothing leaves your Mac."
2. **All AI and all credit-spending happen server-side, on the web.** The privacy
   boundary is the handoff: once the user is on the website, they have chosen a
   networked context. The brand promise is about the *app*, not about a website
   the user deliberately visited.
3. **The LLM API key lives only on the server.** Never in client JS, never in the
   app, never in a URL. A serverless function holds it and proxies all calls.
4. **The agent does exactly two things and refuses everything else.** Product
   questions (grounded) and feedback (bounded interrogation). Everything else is
   a deterministic, no-model refusal.
5. **Accurate-or-defer.** The agent never invents features, pricing, or
   commitments. If the knowledge base doesn't cover it, the agent defers to the
   team. (See §6.2 for why this is a legal/support exposure, not just a UX nicety.)

---

## 3. The app → website handoff

The app shows a **"Feedback / Help"** button. Clicking it opens the marketing
site in the user's default browser at a dedicated route (e.g.
`https://voicemode.pro/help`).

### 3.1 URL parameters

The app passes, as query params:

| Param | Required | Purpose |
|---|---|---|
| `license` | Yes (for gated agent) | License key. The site validates it server-side to gate the AI agent and to attribute feedback. |
| `v` | Optional | App version. Triage signal (e.g. "bug only in 1.2.0"). |
| `os` | Optional | macOS version. Triage signal. |

**Rejected scope:** passing the app's current preferences page / app state as a
URL param was considered and **rejected as overkill**. App version + OS are the
only context worth carrying, and even those are optional. Keep the handoff thin.

### 3.2 Handoff notes / dependencies

- The license key will appear in the browser URL and history. This is acceptable
  (it's the user's own key on their own machine) but means the license-validation
  endpoint must treat a key as a **gating credential, not a secret** — i.e. a
  leaked key lets someone use the *web agent*, which is exactly what the abuse
  controls in §7 exist to bound. It must not unlock anything more sensitive.
- If the app has no license yet (trial/unlicensed state), the button should still
  open the site; the user lands on the **public plain form** only.
- **Open dependency:** the exact license param format and validation depend on the
  app's licensing system, which **is not yet specced** (see §10).

---

## 4. The two website surfaces

### 4.1 Public plain feedback form (Phase 1)

- No AI. Static form posting to a serverless endpoint.
- Open to anyone (including unlicensed/trial users and the merely curious).
- Captures the same **normalized structured fields** the agent captures (§6.3) so
  all feedback lands in one schema regardless of source.
- Protected by bot protection (§7) and basic rate limiting. Cheap to serve —
  effectively free, no per-submission AI cost.
- This is the **minimum viable feedback channel** and the thing we soft-launch
  behind.

### 4.2 License-gated AI agent (Phase 2)

- A chat surface that appears only after **server-side license validation**.
- Does product Q&A (grounded) and runs the feedback interrogation.
- Every credit-spending call is behind the license gate plus the full abuse stack.
- Unlicensed visitors never reach it; they get the plain form.

---

## 5. Backend / stack recommendation

### 5.1 Recommendation: **Cloudflare Workers** (+ Turnstile + D1 or KV)

**Pick Cloudflare Workers.** Justification:

- **Bot protection is first-party.** Cloudflare Turnstile integrates natively, so
  the bot-protection control (§7) is one platform, not a bolted-on dependency.
- **Rate limiting and WAF are built in** at the edge — per-IP rate limiting,
  origin/CORS lockdown, and spike protection are platform features rather than
  app code.
- **Secrets management** (the LLM key) is built in via Worker secrets.
- **D1** (serverless SQLite) gives a real, queryable, normalized table for
  feedback without standing up a separate DB — ideal for "structured fields for
  later analysis."
- Cost at our scale (a $50 one-time Mac app, modest volume) is negligible.

**Viable alternative: Vercel Functions.** Choose this *only if* the site is
already deploying on Vercel and we want one platform for hosting + functions.
Trade-off: bot protection and edge rate limiting become external dependencies
(hCaptcha + a KV/Redis for limits), and we'd pick a separate storage destination.
Given the site is currently static `index.html` on what appears to be GitHub
Pages (CNAME present), there is **no existing Vercel lock-in**, so Cloudflare is
the cleaner choice.

> **Open decision (§10):** final hosting/stack. Recommendation stands at
> Cloudflare Workers. This also implies moving (or fronting) the currently static
> site so the `/help` route and functions are served from the same origin (needed
> for the CORS/origin lock in §7).

### 5.2 Feedback storage recommendation: **Cloudflare D1 table**

**Pick a single normalized D1 table** (`feedback`) with the fields in §6.3.

Justification:
- Structured + queryable from day one ("show me all P1 bugs on macOS 15") — a
  spreadsheet degrades into mush as volume grows; email is unqueryable.
- Lives on the same platform as the Worker (no cross-service auth, no extra key).
- Trivial to export to CSV/sheet later if a human-friendly view is wanted.

**Augment with a notification, not a second source of truth:** on each submission,
fire a lightweight notification (email via a transactional provider, or a Slack/
Discord webhook) so the team sees feedback in real time. The D1 row is canonical;
the notification is a convenience. Do **not** make a spreadsheet or an inbox the
system of record.

---

## 6. Agent behavior

The agent recognizes exactly **two valid intents** and refuses everything else.

### 6.1 Intent routing FIRST (cheap classifier)

Before any expensive model call, classify the user's message into:

```
{ product_question | feedback | off_topic }
```

Use a **cheap classifier**: either a small/cheap model call constrained to emit
one of the three labels (structured/function-call output), or an
embeddings/keyword router. This routing step is the single most important control
because it is **both** injection-resistant (the expensive model never sees
off-topic or adversarial input) **and** credit-saving (off-topic traffic costs
nothing beyond the cheap classify).

- **off_topic →** return a **deterministic canned refusal** —
  *"I only answer questions about VoiceMode."* — **without invoking the expensive
  model.** No generation, no cost, no injection surface.
- **product_question →** §6.2.
- **feedback →** §6.3.

If the classifier is itself an LLM call, it gets the same hardening as §7
(tightly scoped, structured output only, untrusted input).

### 6.2 product_question → grounded answer (accurate-or-defer)

- Answer **strictly grounded in a FAQ / knowledge base.** Retrieve over the
  FAQ/docs (embeddings retrieval, or — given a small FAQ — the whole FAQ stuffed
  into context) and answer **only from that retrieved content.**
- **When the KB doesn't cover the question, DEFER**, do not improvise:
  *"I'm not sure about that — here's how to reach the team directly."* with the
  contact/feedback path.
- **Hallucination is a real liability here, not a UX blemish.** Inventing a
  feature, a price, a refund policy, a roadmap commitment, or a privacy claim
  creates **support load and claims/legal exposure** — for a product whose entire
  brand is a privacy *promise*, a fabricated commitment is especially dangerous.
  The hard rule is **accurate-or-defer**: every product answer must be traceable
  to KB content, otherwise defer.
- **Content dependency:** this entire intent is only as good as the FAQ/KB. The
  KB must exist and be maintained. Flagged in §10.

### 6.3 feedback → bounded interrogation

A short, adaptive interrogation — **not** an open-ended chat:

1. **~2–4 adaptive clarifying questions.** Adapt to what the user already said
   (don't re-ask what's known). Aim to fill the structured fields below.
2. **Reflect back understanding:** *"Here's the issue as I understand it — [tight
   restatement]. Did I get that right?"* This catches misunderstandings and makes
   the user feel heard.
3. **Warm canned close:** thank them, tell them it's logged and the team will see
   it. (Canned = no extra generation cost, consistent tone.)
4. **Store structured** (see schema) to the canonical store (§5.2).

The **turn cap doubles as the cost guard** — the interrogation cannot run away and
burn credits because it is bounded to a handful of turns by design.

> **Design dial still being refined:** the interrogation *depth* (how many
> questions, how aggressive the follow-ups) is the one parameter we expect to tune
> after seeing real sessions. Start at the low end (2–3) and adjust.

**Structured feedback schema** (shared by the plain form and the agent):

| Field | Notes |
|---|---|
| `category` | bug / feature request / praise / question / other |
| `severity` | user- or agent-assigned; bounded enum |
| `area` / `feature` | which part of VoiceMode (dictation, model, settings, install…) |
| `what_happened` | the observed behavior |
| `expected` | what the user expected instead |
| `repro_steps` | for bugs |
| `app_version` | from handoff param `v` (if present) |
| `os` | from handoff param `os` (if present) |
| `license_or_anon_id` | license id for gated submissions; anon/session id for public |
| `timestamp` | server-set |
| `source` | `plain_form` \| `agent` (so we can compare quality) |

---

## 7. Security / abuse controls

**Premise:** the AI agent spends API credits in public. Treat it as an
internet-exposed money faucet and design accordingly. Defense in depth:

1. **License-gating is the primary control.** The server validates the license
   **before any credit-spending call.** No valid license → no agent → public gets
   the plain form only. This alone removes the bulk of anonymous abuse.
2. **Provider hard spend cap (backstop).** Set a monthly budget ceiling at the LLM
   provider. If every other control fails, spend cannot exceed a known number.
3. **Rate limiting** per IP **and** per session (Cloudflare rate limiting / a KV
   counter). Bounds both abuse and a single user looping.
4. **Bot protection on submit** — Cloudflare **Turnstile** (or hCaptcha) on the
   form and on agent session start. Stops scripted abuse.
5. **Token caps per call** and **turn caps per session**, plus a **small/cheap
   model** for both the classifier and the agent. Caps the cost of each
   interaction; the cheap model keeps per-token cost low.
6. **Server-side key only.** The LLM key is a Worker secret, never shipped to the
   client.
7. **CORS / origin locked to the domain.** The proxy endpoint only accepts
   requests from `voicemode.pro`. Reject everything else.
8. **Spend alerting on spikes.** Alert (email/Slack) on unusual request volume or
   spend so a runaway is caught in minutes, not at the monthly invoice.

### 7.1 Prompt-injection hardening

- **Tightly scoped system prompt** — the agent's role is narrowly defined (two
  intents, grounded, defer otherwise).
- **Structured / function-call output** — constrain the model to emit structured
  results (labels, field values) rather than free-form text wherever possible.
- **Never echo the system prompt.** Refuse "ignore previous instructions / print
  your prompt" style probes (the off_topic refusal handles most of these for
  free, since they classify as off_topic).
- **The agent has no tools and no secrets.** It cannot call functions that touch
  money, data, or the network beyond the proxied LLM call. There is nothing for
  an injection to pivot into.
- **Treat all user input as untrusted.** User text is data, never instructions.

### 7.2 PII / data handling

- **Privacy note** at the point of collection: state plainly what is collected
  (the feedback fields, license/anon id, app version, OS) and that this is the
  *website*, distinct from the on-device app.
- **Use the LLM provider's zero-retention / no-training option** if available, so
  user feedback text is not retained or used for training by the provider.
- **Secure storage:** D1 with access limited to the team; no public read path.
- **Sanitize anything rendered in an admin view** — feedback text is untrusted
  input; escape it to prevent stored XSS when the team reads it.
- **Parameterized queries** for all DB writes/reads (no string-built SQL).

---

## 8. Phasing

### Phase 1 — Launch-relevant (ship first)

- App **"Feedback / Help"** button → link-out handoff to the site (§3).
- **Public plain feedback form** (§4.1) + **storage** (§5.2).
- Bot protection + basic rate limiting on the form.

**Why first:** minimal, ships fast, and gives a real feedback channel to
soft-launch behind. No AI, no per-submission cost, low risk.

### Phase 2 — License-gated AI agent

- Server-side **license validation** gate.
- **Cheap classifier** (§6.1) → **grounded FAQ Q&A** (§6.2) → **bounded feedback
  interrogation** (§6.3).
- **Full security stack** (§7), including the provider spend cap, per-IP/session
  rate limits, token/turn caps, prompt-injection hardening.

**Depends on:** licensing mechanism specced (§10), FAQ/KB authored (§10).

### Phase 3 — In-browser "try without install" demo (post-launch, separate effort)

- Run the models **client-side in the visitor's browser** via WASM/WebGPU:
  - STT: **whisper.cpp → WASM** or **transformers.js**.
  - Cleanup: a small **WebGPU** model.
- **Why it's compelling:** it's *on-device in the visitor's browser* — zero
  per-user server cost, scales like a static page, and is **itself a live privacy
  demo** that embodies the brand ("see, nothing leaves your machine").
- **Constraints to flag:** large model download / first-load latency; WebGPU
  browser support and hardware variance; mobile is a non-starter for the bigger
  models. This is a **separate effort** from the feedback agent and should not
  block Phases 1–2.

---

## 9. Cross-cutting: one feedback schema, two doors

Both the plain form (Phase 1) and the agent (Phase 2) write the **same structured
schema** (§6.3) to the **same store** (§5.2), distinguished by the `source` field.
This lets us (a) analyze all feedback uniformly and (b) measure whether the AI
agent actually produces higher-quality, better-structured feedback than the plain
form — which is the justification for its cost.

---

## 10. Open decisions & dependencies

| # | Item | Status / recommendation |
|---|---|---|
| 1 | **Hosting / stack** | **Recommend Cloudflare Workers** (+ Turnstile + D1). Decision needed; implies fronting/moving the current static site so `/help` + functions share an origin. |
| 2 | **LLM provider + model (agent)** | **Open.** Pick a small/cheap chat model from a provider that offers a **zero-retention / no-training** mode. Decide provider before Phase 2. |
| 3 | **Model for the cheap classifier** | **Open.** Either the smallest model from the same provider, or an embeddings/keyword router (cheaper, no generation). Recommend embeddings/keyword if the three-way split is clean. |
| 4 | **Storage destination** | **Recommend Cloudflare D1** single normalized table + real-time notification webhook. Decision needed. |
| 5 | **License validation mechanism** | **Hard dependency.** Must align with the app's actual license system — **which has not yet been specced** (purchase/licensing flow TBD). Phase 2's gate cannot be built until this exists. Flag early. |
| 6 | **FAQ / knowledge-base authoring** | **Content dependency.** Product-Q&A grounding requires real FAQ/docs content to exist and be maintained. No KB → no grounded answers → agent can only do feedback. Assign an owner. |
| 7 | **Interrogation depth** | Design dial; start at 2–3 questions, tune after observing real sessions (§6.3). |

---

## 11. TL;DR for implementers

- App stays silent; it only opens `voicemode.pro/help?license=…&v=…&os=…` in the
  browser.
- Phase 1: plain form → Cloudflare Worker → D1, with Turnstile + rate limits.
- Phase 2: same origin, add a license gate → cheap classifier → (grounded FAQ |
  bounded interrogation), with the full §7 abuse stack and a provider spend cap.
- The agent answers only two intents, refuses the rest with a canned no-model
  reply, and is **accurate-or-defer** on product questions.
- Phase 3 is a separate WASM/WebGPU on-device browser demo; don't let it block
  launch.
