# Hands-Free Features — Staged Copy Draft

Status: DRAFT — not published. Branch: `marketing/hands-free-copy`  
Features: hands-free auto-stop · voice send/cancel · on-device voice editing  
Do NOT merge to main until features ship.

---

## Background / positioning notes

The existing site is anchored on "Private dictation for Mac" with three pillars:
on-device, no subscription, works everywhere. That foundation is solid.

The new features shift the product from *push-to-talk* to *truly hands-free*. The
most important thing to communicate is not just convenience but the privacy angle:
voice editing powered by a **local** LLM means competitors can't match this without
sending text to the cloud. Lead with that. These features close the loop — you can
now dictate, review, revise, and send without touching the keyboard, and nothing
leaves the Mac at any step.

Goal: tighten the existing scattered "on-device" mentions into one unified story
("start to send, all on your Mac"), and slot the three new features into the
showcase section as a natural extension of step 01 (privacy) and step 02
(transcription + polish).

---

## OPTION A — Tightest lift: keep existing tagline, extend the hero sub-line

Existing tagline (hero):
> Private dictation for Mac.  
> **No cloud. No subscription.**

Proposed replacement sub-line (currently: "Press one key and speak…"):
> Press a key — or just start talking. Speak, edit, and send entirely by voice.  
> **Everything runs on your Mac. Nothing goes anywhere.**

Alt variant (more feature-forward):
> Speak, auto-stop, edit, send. The whole dictation workflow, hands-free.  
> **100% on-device. Your words never leave your Mac.**

---

## OPTION B — Stronger hero revision (recommended if the hands-free release is a major update)

Hero tagline, line 1 (replaces "Private dictation for Mac."):
> Hands-free dictation for Mac.

Hero tagline, line 2 (keeps existing):
> **No cloud. No subscription.**

Hero sub-line:
> Say it. Edit it. Send it. Start to finish — no keyboard required, nothing leaves  
> your machine. **On-device Whisper + local LLM.** One app, $50, yours forever.

Rationale: "Hands-free" is more concrete than "private" as a headline hook;  
privacy becomes the reinforcing reason *why* it's hands-free (no cloud to phone home
to). The sub-line then delivers both capability AND the privacy pay-off.

---

## Feature section — new showcase steps (insert after step 02 or group as 02b/02c/02d)

The existing steps 01–04 stay. These three slot in after step 02 (Transcription &
polish), before step 03 (One hotkey). They share the "Private by design" screenshot
group (data-shot="0") until new screenshots exist.

---

### Step: Hands-free auto-stop

Step number label: `02b — Hands-free`  
Headline: **Stop talking. It stops recording.**

Body:
> Silence detection ends the session automatically — no key to release, no button
> to tap. Speak your thought, trail off, and your words land. <b>Hold-to-talk still
> works</b> if you prefer it; auto-stop is just there when you don't.

Chips:
- `Silence detection`
- `No key required`
- `Hold or auto`
- `Adjustable threshold`

Short form (chip label only): **Auto-stop**  
One-liner for pricing bullet: **Hands-free auto-stop.** Silence ends the recording — no key needed.

---

### Step: Voice send & cancel

Step number label: `02c — Voice commands`  
Headline: **Say "send." It sends.**

Body:
> After VoiceMode types your text, say <b>"send"</b> to press Enter and submit,
> or <b>"cancel"</b> to discard it — no hands required. Stay in the thought,
> not the interface.

Chips:
- `"send" → Enter`
- `"cancel" → discard`
- `Configurable commands`
- `Works in any app`

Short form (chip label only): **Voice send & cancel**  
One-liner for pricing bullet: **Say "send" or "cancel."** Submit or discard without touching the keyboard.

---

### Step: On-device voice editing

Step number label: `02d — On-device editing`  
Headline: **Say the edit. Local LLM does it.**

Body:
> Say <b>"edit"</b> or <b>"change"</b> followed by your instruction — "make it
> more formal", "change tomorrow to Tuesday", "shorter" — and a model running
> <b>entirely on your Mac</b> revises the text. No API call. No text in transit.
> Nothing leaves your machine.

Chips:
- `Local LLM`
- `Natural language edits`
- `100% on-device`
- `Works offline`
- `No API key`

Short form (chip label only): **On-device voice editing**  
One-liner for pricing bullet: **On-device voice editing.** Say the revision — local LLM applies it, nothing leaves your Mac.

---

## Privacy unification — proposed rewrite of manifesto beat 2

Existing (beat 2, "Private by design"):
> Every word is transcribed **locally, with on-device Whisper**. Nothing is uploaded,
> nothing is stored on a server, no account required — your voice never leaves your Mac.

Proposed (tightens "on-device" across transcription AND editing):
> Every word is transcribed **locally, with on-device Whisper**. Every edit is
> processed by a **local model on your Mac**. Nothing is uploaded, nothing is stored
> on a server, no account required — your voice, your text, and your edits stay
> on your machine from start to send.

Rationale: the original copy only covers transcription. Now that editing also runs
locally, the copy should say so — it's a stronger privacy claim AND differentiates
from cloud competitors that would have to send text to an API for the editing step.

---

## Pricing card — new bullet list item

Add after the existing "100% on-device" bullet:

> **Hands-free, start to send.** Auto-stop, voice commands, and on-device editing —
> no keyboard required, nothing leaves your Mac.

Or as two separate bullets if space allows:

> **Hands-free auto-stop.** Silence ends the recording — no key needed.  
> **On-device voice editing.** Say the revision — local LLM, zero cloud.

---

## Short-form / social copy (future use)

**Twitter/X thread opener:**
> VoiceMode now lets you dictate, revise, and send without touching your keyboard.
>
> Auto-stop on silence. Say "send" to submit. Say "change this to past tense" and
> a local model fixes it — nothing leaves your Mac.
>
> Hands-free dictation, start to finish.

**App Store / Gumroad blurb addition:**
> Now hands-free: silence detection auto-stops the recording; say "send" to submit
> or "cancel" to discard; and on-device voice editing lets you speak a revision
> ("more formal", "shorter", "fix that date") — all processed locally, nothing
> uploaded.

---

## Open questions before publishing

1. What's the local model for editing? Name it if it's known (e.g., Whisper + phi-3
   mini, llama 3, etc.) — specificity builds trust on the privacy claim.
2. Is auto-stop on by default or opt-in? The copy above frames it as opt-in ("still
   works if you prefer"). Confirm before publishing.
3. Do we have a screenshot for the editing/voice-command UI? The draft above falls
   back to data-shot="0" (general settings); a dedicated screenshot would strengthen
   step 02d significantly.
4. Voice command word list — are "send"/"cancel"/"edit"/"change" fixed or
   user-configurable? Affects chip copy ("Configurable commands").
