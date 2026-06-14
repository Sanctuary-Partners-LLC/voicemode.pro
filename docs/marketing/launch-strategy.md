# VoiceMode — Go-To-Market & Launch Strategy

**Status:** Decision-ready draft · **Author:** Marketing strategy pass · **Date:** 2026-06-14
**Product:** VoiceMode — private, on-device voice dictation for Mac
**Launch window:** ~1 week out (target launch week of 2026-06-22)
**Owner:** Sanctuary Partners, LLC

> **TL;DR for the founder.** Lead with the one thing no funded competitor can copy without re-architecting: **the entire pipeline — transcription *and* AI editing — runs on the user's Mac, and you can prove it.** The category's #1 player (Wispr Flow) had a public 2025 privacy incident and still does all transcription in the cloud; that is your wedge. Pair "100% on-device, no account" with "$50 once, not $15/month forever" and you have a sharp, defensible story. The biggest launch lever is a **Show HN + Product Hunt one-two punch backed by a verifiable privacy claim (Little Snitch screenshot showing zero network traffic)**. The riskiest assumption is that one-time pricing can sustain the business against subscription-funded incumbents — decide your update/support model *before* launch, because "owned forever" is a promise you'll have to honor.

---

## 1. Market context & competitive landscape

The Mac dictation market in mid-2026 has clearly split into two camps. Understanding the split *is* the positioning.

| Tool | Pricing model | Where it processes | Privacy posture | Primary gap VoiceMode exploits |
|---|---|---|---|---|
| **Wispr Flow** | Subscription only — $15/mo or $144/yr; free tier capped ~2,000 words/wk. No lifetime option (as of Apr 2026). | **Cloud.** Audio encrypted → AWS → 3rd-party LLMs → text back. Transcription "always in the cloud." | Had a **2025 privacy incident**: caught sending audio + window screenshots to servers, banned the user who surfaced it, CTO later apologized. Added opt-in "Privacy Mode" (zero-retention) after — but it's a *policy promise, not verifiable architecture*. | Cloud dependency + recurring cost + trust deficit. The market leader is your perfect foil. |
| **superwhisper** | Freemium + sub ($8.49/mo, $84.99/yr) **and** a one-time lifetime ($249.99). Free tier runs local Whisper. | Hybrid — local models on free tier, cloud models on paid. | Better than Wispr; local option exists. | Lifetime is **5× your price** ($249.99 vs ~$50); paid value tied to cloud models. You're the affordable, fully-local one. |
| **MacWhisper** | One-time: Free / Pro $69 / Pro Max $149 (or $29.99/yr App Store). | **Fully on-device** (Whisper on CPU/Neural Engine). | Strong — no audio uploaded. | Built for **file/batch transcription & subtitling**, not fast everywhere-you-type *dictation*. Different job. No live AI voice-editing loop. |
| **Aqua Voice** | Subscription — ~$8/mo (annual). | **Cloud** ("Avalon" model, tuned for code/technical vocab). | Cloud processing; explicit privacy trade-off for speed. | Privacy + recurring cost. Strong with developers on accuracy — contest on privacy, not raw code-vocab accuracy. |
| **Apple Dictation** | Free, built in. | On-device on Apple Silicon **in many but not all cases** — Apple docs still describe server fallback; may retain data up to 6 months; search fields can transmit text. | "Mostly private, not guaranteed." | The free default. Beat it on **accuracy, polish (filler-word/punctuation cleanup), one-hotkey UX, and a *guaranteed* no-cloud claim** Apple won't make. |
| **Talon Voice** | Free personal use; Pro/beta perks via Patreon (~$25/mo beta). | On-device. | Strong; accessibility-first. | **Steep learning curve**, built for voice-*coding* and full computer control via Python scripting. You win on "zero setup, just talk." Different user. |

**Sources (all accessed 2026-06-14):**
- Wispr Flow pricing: [eesel AI](https://www.eesel.ai/blog/wispr-flow-pricing), [getvoibe](https://www.getvoibe.com/resources/wispr-flow-pricing/) · Privacy: [Wispr Flow Privacy page](https://wisprflow.ai/privacy), [ModelPiper on the 2025 incident](https://modelpiper.com/blog/wispr-flow-privacy-incident), [getvoibe "Is Wispr Flow Safe?"](https://www.getvoibe.com/resources/is-wispr-flow-safe/)
- superwhisper pricing: [getvoibe](https://www.getvoibe.com/resources/superwhisper-pricing/), [spokenly](https://spokenly.app/blog/superwhisper-pricing)
- MacWhisper pricing: [getvoibe](https://www.getvoibe.com/resources/macwhisper-pricing/), [daveswift](https://daveswift.com/macwhisper/)
- Aqua Voice: [getvoibe](https://www.getvoibe.com/resources/aqua-voice-pricing/), [spokenly](https://spokenly.app/blog/aqua-voice-review)
- Apple Dictation: [getvoibe guide](https://www.getvoibe.com/resources/dictation-mac/), [VoiceScriber](https://voicescriber.com/apple-dictation-private-offline-alternative)
- Talon: [Spokenly comparison](https://spokenly.app/comparison/talon-voice), [Hands-Free Coding review](https://handsfreecoding.org/2021/12/12/talon-in-depth-review/)
- Launch tactics: [Screen Charm PH guide for macOS apps](https://screencharm.com/blog/how-to-launch-on-product-hunt), [DEV indie launch strategy](https://dev.to/kanta13jp1/indie-dev-launch-strategy-getting-traction-on-producthunt-hackernews-and-reddit-18g6)

### The strategic read
There is a clean, **unclaimed position**: *the only Mac dictation app where the full pipeline — transcription AND AI editing — runs locally, sold once.*
- MacWhisper is on-device but is a transcription/subtitle tool, not a dictation-everywhere tool, and has no live AI editing.
- superwhisper has a local option but charges cloud-model prices and 5× your lifetime price.
- Wispr/Aqua are cloud-first and recurring — and Wispr carries a trust scar.
- Apple is free but can't promise "never the cloud," and has no polish/editing layer.

VoiceMode sits in the gap: **as private as MacWhisper, as fluid as Wispr, cheaper than all of them, and with a hands-free AI-editing loop none of them can match locally.**

---

## 2. Positioning

### Positioning statement
> **For privacy-conscious Mac users who dictate every day, VoiceMode is the voice-to-text app that runs entirely on your machine — transcription, cleanup, and AI editing all on-device — so nothing you say ever touches the cloud. Unlike Wispr Flow and Aqua Voice, which stream your voice to their servers and bill you every month, VoiceMode is a one-time $50 purchase you own forever, with no account and no network connection required.**

### The three differentiation pillars (in priority order)
1. **100% on-device — and you can prove it.** Not "encrypted in transit," not "Privacy Mode you have to trust." There is *no send-to-cloud switch because there is no cloud.* This is the lead. The new hands-free **on-device voice editing** is the proof point competitors structurally can't copy: doing AI text-revision locally is the hard part everyone else outsources to an API.
2. **Pay once, own it forever.** ~$50 one-time vs ~$15/mo (Wispr) / $8–10/mo (Aqua/superwhisper). Pays for itself in ~90 days, then free forever. No subscription fatigue, no account, no rug-pull.
3. **Effortless & everywhere.** One hotkey, works in any app, 99 languages, zero setup, and now **fully hands-free** — auto-stop on silence, say "send"/"cancel," speak an edit. Privacy that you don't have to *work* for.

> **Messaging order matters.** Privacy is the wedge (why you're different and trustworthy), pricing is the closer (why you're a no-brainer), ease is the reassurance (you don't sacrifice anything to get the first two). Lead privacy → land price → reassure on ease.

---

## 3. Target audiences / ICPs

Ranked by acquisition efficiency at launch (reachability × intensity of need × willingness to pay once).

| # | ICP | Why they buy | Where they are | Hook |
|---|---|---|---|---|
| **1** | **Privacy-conscious power users** (the "I run Little Snitch / I read the privacy policy" crowd) | Will not put their voice through someone's cloud, period. Actively distrust Wispr post-incident. | HN, r/privacy, r/macapps, Mastodon, Lobsters | "Your voice never leaves your Mac. Verify it yourself with Little Snitch." |
| **2** | **Developers & technical Mac users** | Dictate commit messages, PR comments, Slack, docs; value local-first; allergic to subscriptions; influential. | HN/Show HN, r/macapps, r/programming, X dev circles | "On-device dictation that doesn't phone home. $50, own it." |
| **3** | **Writers, founders, knowledge workers** who dictate volume | Speed (3× faster than typing), clean output, cost over time. | Product Hunt, indie/Mac newsletters, X | "Dictate a draft in your voice — polished, private, and paid for once." |
| **4** | **Regulated / confidential professions** (legal, medical, therapy, finance) | Compliance & confidentiality make cloud dictation a non-starter; on-device = defensible. | Niche communities, SEO ("HIPAA dictation Mac", "private legal dictation") | "Dictation you can use on privileged/confidential matters — nothing leaves the device." |
| **5** | **Accessibility / RSI / hands-free users** | New hands-free loop (auto-stop, voice send, voice edit) lowers the barrier vs Talon's learning curve. | r/accessibility, RSI/disability communities, Talon refugees | "Hands-free dictation with no scripting and no learning curve." |

**Focus for launch:** go hard at **ICPs 1 & 2** in week one — they cluster on HN/Reddit, convert on a credible privacy claim, and amplify. ICPs 3–5 are post-launch SEO/content plays. Don't dilute launch-day messaging trying to talk to all five.

> ⚠️ **Regulated/medical (ICP 4) — handle with care.** "HIPAA-friendly" is a powerful SEO/positioning angle but a legal one. On-device processing is a *strong* defensible claim ("your data never leaves the device, so there's no third party to trust"); avoid explicit compliance *certifications* you can't back. Frame as architecture ("nothing leaves your Mac"), not certification.

---

## 4. Messaging pillars & proof points

| Pillar | One-liner | Proof points to show |
|---|---|---|
| **Truly private** | "Nothing leaves your Mac. There's no cloud to leave to." | On-device Whisper; local LLM (Apple Foundation Models on macOS 26+, bundled Llama 3.2 1B otherwise); no account; **Little Snitch / network-monitor screenshot showing zero traffic**; permissions visible in-app. |
| **Pay once** | "$50. Own it forever. No subscription." | Side-by-side: VoiceMode $50 once vs Wispr $144/yr vs Aqua ~$96/yr. "Pays for itself in 90 days." |
| **Hands-free, end-to-end** *(new, stage at launch)* | "Say it, edit it, send it — without touching the keyboard." | Auto-stop on silence; "send"/"cancel" voice commands; **on-device voice editing** ("make it more formal" → local LLM revises). The editing demo is the hero GIF. |
| **Works everywhere, zero setup** | "One hotkey. Any app. 99 languages." | Demo across Notes, Slack, code editor, address bar; filler-word/punctuation cleanup; custom vocabulary. |

**The single most persuasive asset to build:** a screen recording that shows (a) speaking, (b) saying "edit — make that more concise," (c) the text revising on screen, with (d) a network monitor in the corner showing **zero outbound traffic** the entire time. That one clip *is* the differentiation, demonstrated. Prioritize it above all other content.

---

## 5. Naming & taglines

Keep the **VoiceMode** name. Refine the tagline to carry both privacy and the new hands-free story.

**Recommended primary tagline:**
> **VoiceMode — Private voice dictation for Mac. Nothing leaves your machine.**

**Hero sub-line (recommended):**
> Speak, edit, and send — entirely by voice, entirely on your Mac. On-device Whisper + a local LLM. One hotkey. $50, yours forever.

**Tagline options (A/B candidates):**
1. *Private dictation for Mac. No cloud. No subscription.* — (current; safe, proven, privacy-first)
2. *Dictation that never leaves your Mac.* — (sharpest privacy claim; recommend for paid/social)
3. *Say it. Edit it. Send it. All on your Mac.* — (leads with new hands-free capability)
4. *The dictation app with no cloud to trust.* — (direct shot at the Wispr trust gap)
5. *Your voice. Your Mac. Nobody else.* — (emotional/privacy)

**Recommendation:** keep **#1 as the homepage anchor** (it's tested and clear), use **#2 in ads/social/HN title**, and deploy **#4 in comparison/SEO content** where the contrast does the work. Avoid renaming the product or over-rotating the hero on "hands-free" — privacy is the durable position; hands-free is the launch *news*.

---

## 6. Channel strategy

Ranked by expected ROI for a solo/indie Mac app with this exact positioning.

### Tier 1 — primary launch channels (where the privacy story lands)
- **Hacker News — "Show HN: VoiceMode – on-device voice dictation for Mac (no cloud, $50 once)."** Highest-leverage channel for ICPs 1 & 2. The HN crowd *rewards* local-first, one-time-pricing, anti-subscription stories — and is primed to be skeptical of cloud dictation after the Wispr incident. Post the founder story + the verifiable-privacy angle. Be present in comments all day; answer the "how is editing local?" question with specifics (Apple Foundation Models / Llama 3.2 1B). **This is your #1 bet.**
- **Product Hunt.** Launch **12:01 AM PST**; consider a **weekend launch** (Sat needed only ~366 upvotes vs ~633 Mon for #1 — easier for an indie without a big list). Tagline + gallery + the network-monitor demo GIF. Prep: PH account active 7+ days ahead, line up first-comment, notify any list you have. Coordinate so HN and PH don't land the same hour (stagger by a day).
- **Reddit — r/macapps** (primary), plus r/apple, r/privacy, r/SideProject. r/macapps is the exact audience. Lead with a genuine demo, not a sales pitch; "I built a fully-on-device dictation app, no subscription" is the right framing. Engage, don't broadcast.

### Tier 2 — amplification
- **X/Twitter:** founder thread = the hands-free + zero-network demo clip. Tag/engage indie-Mac and privacy communities. The editing-with-zero-traffic clip is built to be quote-tweeted.
- **Indie & Mac newsletters:** pitch to relevant Apple/indie roundups and "private software" lists. Even one good newsletter placement outperforms most paid spend at this stage.
- **Mastodon / Lobsters:** small but high-fit for the privacy/dev crowd; cross-post the Show HN.

### Tier 3 — durable / post-launch
- **SEO content** (see §8): comparison pages and "private dictation" intent — compounding, not launch-day.
- **YouTube / demo:** a 60–90s demo + a "is your dictation app sending your voice to the cloud? here's how to check" explainer (rides the privacy angle, evergreen).
- **App directories:** AlternativeTo, the "vs Wispr/superwhisper" comparison sites already ranking — get VoiceMode listed as the on-device, one-time alternative.

> **Biggest leverage point:** the combination of **Show HN + a screenshot proving zero network traffic**. The claim ("on-device") is common; *proving it on camera* is rare and is exactly what converts a skeptical technical audience. Spend disproportionate effort there.

---

## 7. The plan — pre-launch, launch day, post-launch

### Pre-launch (Days 1–7)

**Content & site (Days 1–4)**
- [ ] **Hero demo video/GIF** showing dictate → voice-edit → "send", with a **network monitor showing zero traffic** in-frame. *(Highest priority asset.)*
- [ ] Stage the **hands-free copy** into the live site (auto-stop, voice send/cancel, on-device editing) — already drafted on `marketing/hands-free-copy`; merge/adapt at launch.
- [ ] Landing page polish: clear headline ("Private dictation for Mac. No cloud."), 3–5 screenshots/GIF, FAQ (incl. "How do I know it's really on-device?"), comparison table vs Wispr/superwhisper/Aqua.
- [ ] Add a **comparison/"how to verify it's private" section** to the page (this doubles as SEO).
- [ ] Confirm purchase flow (Gumroad/Stripe/etc.), license delivery, refund policy, download + notarization, system requirements (Apple Silicon? macOS 26 for Foundation Models?).
- [ ] Resolve the [open questions](#11-risks--open-questions) that affect copy (model name, auto-stop default, configurable commands).

**Channel prep (Days 3–6)**
- [ ] Write the **Show HN** post + founder backstory (the "why I built this" — privacy motivation).
- [ ] Prep **Product Hunt**: gallery assets, tagline, first comment, maker comment, 7+ day-old active account, hunter if using one.
- [ ] Draft **r/macapps** post (demo-led, not salesy) and X launch thread.
- [ ] Build a tiny **email capture / "notify on launch"** if any pre-buzz exists; warm up any existing audience.
- [ ] Prepare **answers to predictable hard questions**: "how is the LLM editing local?", "Apple Silicon only?", "what about updates if I pay once?", "how is this different from MacWhisper / Apple Dictation?"
- [ ] Decide and document **launch offer** (see §9).

**Dry run (Day 7)**
- [ ] Full purchase → download → install → activate test on a clean Mac.
- [ ] Proofread all copy; verify every privacy claim is literally true (legal exposure if not).
- [ ] Schedule posts; confirm timezones (PH at 12:01 AM PST).

### Launch day
- [ ] **12:01 AM PST** — Product Hunt goes live (or chosen weekend slot).
- [ ] **Morning PST** — Show HN goes live (stagger ~a day from PH if possible to avoid splitting your attention; if same day, space by hours).
- [ ] r/macapps + X thread + Mastodon/Lobsters cross-post.
- [ ] **Be in every comment thread all day.** Response speed and candor on the privacy question is the whole game on HN/Reddit. Don't be defensive about one-time pricing or "Apple Silicon only" — own it.
- [ ] Push to any newsletter contacts / personal network for early PH momentum.
- [ ] Monitor for the inevitable "but how do I *know* it's on-device" — answer with the Little Snitch screenshot every time.
- [ ] Watch checkout funnel + error logs; have a fallback if the store buckles under traffic.

### Post-launch (Weeks 2–6)
- [ ] **Thank-you + ask:** email/DM early buyers, request reviews and an AlternativeTo listing.
- [ ] **Ship SEO content cadence:** "VoiceMode vs Wispr Flow," "private dictation for Mac," "how to dictate without sending your voice to the cloud," "Apple Dictation alternative that's actually private." (See §8.)
- [ ] **Pitch newsletters/blogs** that cover Mac/privacy software with the launch numbers as proof.
- [ ] **Iterate the page** from real objection data (what people asked in comments → FAQ).
- [ ] **Decide the update/support cadence** publicly (turn "pay once" anxiety into trust: "here's how updates work").
- [ ] Consider a **time-boxed launch discount** retro and a "1.x" feature follow-up to earn a *second* HN/PH moment.

---

## 8. SEO / keyword angles

The comparison-site ecosystem (getvoibe, spokenly, weesperneonflow, etc.) is *already* ranking for every competitor's name + "pricing/alternative/privacy." Ride those intents.

**High-intent, high-fit clusters:**
- **Competitor + "alternative":** `wispr flow alternative`, `superwhisper alternative`, `aqua voice alternative`, `macwhisper alternative` (dictation framing).
- **Privacy intent:** `private dictation mac`, `offline dictation mac`, `on-device voice to text mac`, `dictation that doesn't use the cloud`, `is wispr flow private`.
- **Pricing/anti-subscription intent:** `dictation app one-time purchase`, `dictation without subscription`, `lifetime dictation app mac`.
- **Default-beating:** `apple dictation alternative`, `better than mac dictation`, `mac dictation accuracy`.
- **ICP-specific (post-launch):** `private dictation for lawyers/therapists`, `dictation for developers mac`, `hands-free dictation no learning curve`.

**Pages to build (priority order):**
1. **VoiceMode vs Wispr Flow** — the highest-value page; you win on privacy *and* price. Be factual and fair (cite the cloud architecture and the 2025 incident soberly, not as a hit piece).
2. **The private/offline dictation explainer** — "how to tell if your dictation app sends your voice to the cloud" (captures privacy intent, builds trust, evergreen).
3. **VoiceMode vs superwhisper / vs Apple Dictation** — secondary comparison pages.
4. **One-time vs subscription dictation** — owns the anti-subscription intent.

Single-page site today is fine for launch; add these as separate routes/pages right after.

---

## 9. Pricing & launch offer

- **Hold the one-time ~$50.** It is the position. Don't dilute it. It's *half* superwhisper's lifetime, and beats every subscription on TCO within ~3 months — and you say so on the page.
- **Launch offer (recommended):** a **time-boxed early-bird discount** — e.g. **$39 (22% off) for launch week / first N buyers.** Creates urgency for the PH/HN spike without permanently anchoring lower. Announce the end date.
- **Money-back guarantee:** offer a **14–30 day refund** (superwhisper offers 30). Removes the only real friction on a one-time purchase and signals confidence — critical for a brand-new, unknown product.
- **Decide the "forever" terms now.** "Own it forever" needs a definition: do buyers get all 1.x updates free? Major 2.0 — free or paid upgrade? State it plainly on the page. Ambiguity here becomes the #1 HN objection. A clean answer ("all updates to v1 free; we may charge for a major v2 someday, and you'll never be forced to upgrade") builds more trust than silence.
- **Avoid a free tier at launch** — it complicates the one-time story and adds support load. A **refund guarantee plays the role of a trial** without the freemium drag. Revisit later if conversion needs it.

---

## 10. Success metrics

**Launch-day / week-1 (leading):**
- Product Hunt: top-5 of the day (stretch: #1); >300–400 upvotes.
- Show HN: front page; >100 points; comment thread you actively work.
- Traffic: sessions, and **landing→checkout conversion rate** (the number that actually matters).
- **Units sold** + gross revenue, launch week.
- Refund rate (watch as an early product-quality signal).

**Weeks 2–6 (lagging / durable):**
- Organic search impressions/clicks on comparison + privacy keywords.
- Reviews/ratings, AlternativeTo presence, inbound newsletter pickups.
- Word-of-mouth proxy: direct/branded traffic share rising.
- Support volume per 100 sales (proxy for friction and for the cost of "pay once" support).

**North-star for this stage:** **paid conversions per qualified visitor**, plus refund rate. Vanity upvotes don't pay the bills; the conversion rate on a credible privacy claim tells you whether the positioning works.

---

## 11. Risks & open questions

### Biggest leverage points (do these and the launch likely works)
1. **Prove the privacy claim on camera** (zero-network demo). This is the rare, defensible asset.
2. **Win the Show HN thread** with candor and specifics. The technical audience is your amplifier and your harshest fact-checker — give them the real architecture.
3. **Frame against Wispr's trust gap** factually — let the contrast (cloud + subscription + incident vs on-device + once) sell.

### Riskiest assumptions (pressure-test these)
1. **One-time pricing vs subscription-funded incumbents.** Wispr/Aqua have recurring revenue to outspend and out-ship you. Your moat must be the on-device architecture + trust, not feature parity. *Decide the update/support economics before launch so "owned forever" is sustainable.* — **highest-stakes assumption.**
2. **"On-device AI editing" must actually be good.** A local Llama 3.2 1B (or Apple Foundation Models) doing voice-edits is the headline; if the edits are mediocre, the demo backfires in front of the most critical possible audience. Verify edit quality is genuinely impressive before it leads the launch. If it's not launch-ready, **stage it as "coming this release" rather than the hero** and lead on private transcription.
3. **Hardware/OS gating.** Apple Foundation Models need macOS 26+; on-device Whisper + a 1B LLM want Apple Silicon and RAM. If VoiceMode is effectively Apple-Silicon-only or macOS-26-only for the best experience, that shrinks the market and *must* be stated up front — surprises here generate refunds and bad comments.
4. **"Pay once" support burden.** No recurring revenue but ongoing support/macOS-compatibility costs. Model this; it's why the "forever" terms matter.
5. **Differentiation legibility.** "On-device" is claimed by superwhisper and MacWhisper too. Your edge is *full-pipeline* local (editing included) + price + ease — make sure the page makes that distinction obvious, or you blur into the pack.

### Open questions to resolve before launch (copy/claims depend on these)
- [ ] **Exact local model for editing** — name it (Apple Foundation Models / Llama 3.2 1B). Specificity builds the privacy claim.
- [ ] **Auto-stop default** — on or opt-in? (copy currently frames opt-in).
- [ ] **Voice commands configurable?** ("send"/"cancel"/"edit"/"change" fixed or user-set) — affects feature copy.
- [ ] **Dedicated screenshot/recording for the editing & voice-command UI** — needed for the hero asset.
- [ ] **Minimum macOS / hardware** — and how the experience degrades on older/Intel Macs.
- [ ] **"Forever" update policy** — define free vs paid upgrades explicitly.
- [ ] **Refund window** — set and publish (recommend 14–30 days).
- [ ] **Hands-free readiness** — is on-device editing demo-ready for launch day, or staged as "landing soon"?

---

## Appendix — one-paragraph positioning to copy/paste

> VoiceMode is private voice dictation for Mac that runs entirely on your machine — transcription with on-device Whisper, cleanup and AI voice-editing with a local LLM — so your voice and your text never touch the cloud, no account required. Press one key (or just start talking) and speak into any app; trail off and it auto-stops; say "send" to submit or speak an edit like "make that more formal" and a model on *your* Mac revises it. No subscription: $50 once, yours forever. The dictation app with no cloud to trust.
