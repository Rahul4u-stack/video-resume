# Interview prep — AI Video Resume

> Personal rehearsal notes. Not linked from README.

## Q1: Why Hyperframes instead of HeyGen's actual avatar product?

**A:** Two reasons:

1. **An AI avatar of me delivering "I build with AI" is uncanny-valley in the wrong way** — the avatar is doing the building, not me. With Hyperframes I'm writing HTML/CSS/GSAP and orchestrating Claude as a building partner; the artifact is unambiguously something I made.
2. **The coded video can be its own case study** — open the repo, read the README, see the trade-offs. An avatar video is just an output.

## Q2: How did you keep audio and visuals in sync at sub-second precision across 230 words?

**A:** Whisper.cpp produced a **word-level transcript**. I extracted exact start timestamps for every "anchor word" — `$3.4`, `99.9%`, `Visa`, `Mastercard`, `IIT`, etc. — and used those as GSAP timeline cues. Each visual leads its narrated word by **200–500ms** so the eye sees the number just before the voice says it; that's broadcast pacing.

Script changes break sync, so the pipeline is:

```
regen TTS → re-transcribe → re-extract anchor timestamps → update GSAP cues
```

~5 min round-trip per iteration.

## Q3: What's the case for building this with code vs. a low-code tool like Canva or Adobe?

**A:** Two things you can't easily do in a low-code tool:

1. **Deterministic frame capture** means the rendered output is exactly what the preview shows, frame-by-frame — useful when iterating on timing.
2. **The whole project is diff-able** — every visual decision is a Git commit, which is exactly the level of rigor I want recruiters to see when they read the repo.

For a one-off marketing video, Canva wins on speed. For a portfolio artifact about being an AI builder, code wins on signal.

## Bonus: Other questions to be ready for

- **"Why am_adam (American voice) and not a real Indian English voice?"** — Kokoro's bundled set doesn't include Indian English. ElevenLabs has good Indian English but requires API keys + credits, which undercuts the "built end-to-end with free local tools" narrative. The trade-off was authenticity vs. self-contained reproducibility. I went with reproducibility for v1.
- **"What's the build cost?"** — $0. Kokoro TTS is local, Whisper is local, Hyperframes is OSS, the only paid dependency is electricity. Cost was time (~5 days of work).
- **"Walk me through the Paysecure scene — that's the most info-dense one."** — 4 visual beats inside one scene (~28s total): (1) `300+` global integrations; (2) LLM automation block: `2 weeks → 2 days` with Worldpay/Checkout/Stripe chips; (3) Visa+MC tokenization block: `+4.2% auth / -31% CNP fraud`; (4) PRD chips for Recurring Payments, Google Pay, Apple Pay, Crypto. Header (period/company/role) stays pinned; only the lower content swaps. This is the moment I expect recruiters to screenshot.
- **"What didn't work?"** — First try with a Hindi voice (`hm_psi`) generated 94.5s of audio but the English pronunciation was awkward (e.g., "Paysecure" → "Pay-suh-coor"). Switched back to `am_adam` with phonetic spellings in the script (`Rah-hool Ag-ar-wahl`, `Juss-pay`, `P-S-Ps`). First sync attempt with both audio and graphics on the same `data-track-index` caused the playback engine to treat them as competing clips — moved graphics to a separate track to fix.
