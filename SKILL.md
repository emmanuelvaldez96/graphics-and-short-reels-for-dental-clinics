---
name: short-form-video-ads
description: >
  Reusable AI-agent skill that produces a batch of ready-to-post vertical
  short-form video ads (Instagram Reels / TikTok / Shorts) from a topic.
  One run = one batch that shares a single generated setting. Picks a topic,
  writes a Hook/Body/CTA script, generates a voice-over from a cloned voice,
  renders a lip-synced AI talking-head video, restyles it with captions, appends
  a brand outro, and writes a ready-to-post caption + hashtags.
---

# Short-Form Video Ad Factory 🎬

An AI-agent workflow that automates short-form video ad production end-to-end.
**One invocation = one BATCH.** Every reel in a batch shares the same generated
setting; a new setting is generated each run so the look rotates over time.
Default batch = 5 reels (or make just one on request).

## Configure before first use  ← replace these placeholders

```
PRESENTER_SOUL_ID   = <YOUR_SOUL_ID>      # trained AI character / digital twin
CLONED_VOICE_ID     = <YOUR_VOICE_ID>     # cloned voice of the presenter
BRAND_NAME          = <YOUR_BRAND>        # e.g. how the CTA says the brand
OUTRO_CLIP          = <path/to/outro.mp4> # silent brand outro appended to each video
CAPTION_FONT        = <path/to/font.ttf>  # e.g. Anton for burned-in captions
LANGUAGE            = English             # spoken + caption language
ASPECT_RATIO        = 9:16                # vertical
```

## Cost guardrails (money)

- The media provider is a paid/credit plan. Check the credit balance at the start.
- Preflight every paid generation to estimate cost before spending.
- Rough costs: talking-head video ~67 credits, restyle ~45 credits, image/audio
  small → ~115–120 credits per full reel. Show the batch total and get one "go".

## Pipeline (per reel)

### Step 0 — Setup
Check credit balance; verify the presenter character is trained/ready; verify the
cloned voice still exists and reuse it (re-clone only if a new sample is given).
Determine the next batch number.

### Step 1 — Topic
Pick fresh, scroll-stopping, genuinely useful topics for the niche (myth-busting,
habits, common questions). Avoid repeats from prior batches. Honor any theme given.

### Step 2 — Batch setting (shared)
Generate one photoreal, chest-up start image of the presenter in a clean, on-brand
setting at the target aspect ratio. Rotate the setting vs. the previous batch.
Keep this image as the start frame reused for every reel in the batch.

### Step 3 — Script  ← APPROVAL GATE
Write a tight ~13–14s spoken script per topic: punchy HOOK (0–3s), useful BODY
(1–2 sentences), soft CTA. Keep messaging value-first and responsible — no
over-claims or scare tactics.
**STOP here and show the script(s) for approval. Do NOT generate any paid asset
until approved.** After approval, run Steps 4–8 straight through.

### Step 4 — Voice-over
Generate the voice-over from the cloned voice using the full script. Confirm the
duration fits the video model's cap (~15s). For longer scripts, generate one full
audio, split at silence points into ≤15s chunks, render one video segment per
chunk, then concatenate and overlay the original full audio for perfect sync.
**One outfit per video:** reuse the same start image so clothing never changes
within a single video.

### Step 5 — Talking-head video
Render a lip-synced talking-head video from the start image + the voice-over at
the target aspect ratio. Preflight cost, generate, poll, and download the result.

### Step 6 — Restyle + captions
Restyle the video into the signature look and burn in big, readable, spell-checked
captions (upper-case, ~3-word chunks, high-contrast, subtle pop animation). Split
output is concatenated back into one continuous reel with ffmpeg.

### Step 7 — Branding
Append the silent brand outro to every final video (ffmpeg concat, scaled to match).

### Step 8 — Caption & deliver
Write a value-first IG caption (2–4 short lines, one takeaway, soft CTA, a couple
emojis) plus 10–15 targeted hashtags. Deliver a summary table, credits spent /
remaining, and the batch folder path. Never auto-post — the user posts.

## Notes
- Retry a failed video/restyle once, then continue with the rest of the batch.
- Save each batch to its own folder: scripts, captions, all mp4s, and the final
  ready-to-post reel per topic.

---

*A reusable Claude Code skill demonstrating end-to-end automation of AI video ad
production. Configure the placeholders above with your own trained character,
cloned voice, and brand assets.*
