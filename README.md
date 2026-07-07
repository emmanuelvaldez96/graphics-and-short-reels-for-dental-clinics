# Short-Form Video Ad Factory — Claude Code Skill 🎬

A reusable **[Claude Code](https://claude.com/claude-code) skill** that automates
short-form video ad production end-to-end. Give it a topic; it returns a batch of
ready-to-post vertical video ads (Instagram Reels / TikTok / Shorts).

This repository contains the actual **AI-agent workflow** — not just docs. Install
it, configure a few placeholders, and an AI agent can run the whole pipeline.

## What the skill does

```
Topic → Hook/Body/CTA script → cloned voice-over → AI talking-head video
      → restyle + burned-in captions → brand outro → IG caption + hashtags
      → ✅ ready-to-post reel
```

See [`SKILL.md`](SKILL.md) for the full pipeline and configuration.

## Install

1. Copy `SKILL.md` into a folder inside your Claude Code skills directory:

   ```
   ~/.claude/skills/short-form-video-ads/SKILL.md
   ```

2. Open the placeholders in `SKILL.md` and set your own:
   - a trained AI character / digital twin (the on-camera presenter)
   - a cloned voice of that presenter
   - your brand name, outro clip, and caption font

3. In Claude Code, invoke the skill and give it a topic or theme.

## Why it's built this way

- **Reusable:** one command generates a full batch, so a non-technical user can
  produce content on demand.
- **Consistent:** every reel in a batch shares one setting and one outfit.
- **Safe with spend:** credit checks and a cost preflight before any paid step,
  plus a script **approval gate** before spending anything.
- **Responsible:** value-first messaging, no over-claims.

## Skills demonstrated

- Authoring **reusable AI-agent skills / workflows**
- Orchestrating multiple AI services (voice cloning, image, video, restyle)
- Media automation with `ffmpeg` (captioning, concatenation, audio sync)
- Cost/credit guardrails and human approval gates in an automated pipeline

---

*Configure the placeholders with your own assets before use.*
