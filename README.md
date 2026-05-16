# AI Video Resume — Rahul Agarwal

A 94-second video resume coded with [Hyperframes](https://github.com/heygen-com/hyperframes) (HeyGen's open-source HTML video composition framework), narrated with Kokoro TTS, captioned via Whisper, and orchestrated end-to-end with Claude Code.

**The medium is the message:** a PM applying for AI-forward roles, who built the resume itself with AI tooling — in code.

## Watch

[`renders/video-resume_2026-05-16_14-00-02.mp4`](renders/video-resume_2026-05-16_14-00-02.mp4) — 1920×1080, 30fps, 94s, 5.4MB.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  audio/script.txt   ─tts→   audio/narration.wav         │
│       Kokoro-82M (am_adam), local, no API key           │
│                                                          │
│  audio/narration.wav ─whisper→ transcript.json          │
│       Word-level timestamps for scene sync               │
│                                                          │
│  compositions/main-graphics.html (7 scenes + GSAP)      │
│       HTML + CSS + GSAP timeline, paused, deterministic │
│                                                          │
│  index.html  ─render→   renders/*.mp4                   │
│       Hyperframes captures frames headless → ffmpeg     │
└─────────────────────────────────────────────────────────┘
```

## The 7 scenes

| # | Scene | Time | Content |
|---|---|---|---|
| 1 | Hook | 0–10.6s | Name + 7 yrs in tech + companies |
| 2 | Shaadi.com | 10.6–23.2s | 150+ research · +15% DAU · +5% engagement |
| 3 | Juspay | 23.2–42.3s | $3.4M volume · UPI/Cards/Wallets/Bank · 99.9% uptime · 20+ RCAs |
| 4 | Paysecure | 42.3–70.8s | 4-beat: 300+ integrations → 2 wk→2 days (LLM auto) → +4.2% Auth / -31% Fraud (tokenization) → PRD chips |
| 5 | AI bridge | 70.8–79.3s | Outside work: Claude Vision Calorie Estimator · this video · 9-week portfolio |
| 6 | Cred | 79.3–85.5s | IIT · IIM · 7 yrs fintech |
| 7 | CTA | 85.5–94s | Portfolio + LinkedIn links |

## Design system

See [`design.md`](./design.md) — Swiss Pulse mood, dark `#0a0f1f` canvas, blue `#3b82f6` accent (matches portfolio site), Inter typography. High-contrast big numbers; clinical-precise.

## Tech stack

- **[Hyperframes](https://github.com/heygen-com/hyperframes) 0.6.10+** — HTML-based video composition
- **GSAP 3.14** — Timeline animation, paused mode for deterministic seek
- **Kokoro-82M** (via `npx hyperframes tts`) — Local text-to-speech, no API key
- **Whisper.cpp (small.en)** — Word-level transcription for scene sync
- **FFmpeg** — Final frame → MP4 encode
- **Claude Code** — Script iteration, scene authoring, GSAP timeline, sync alignment

## Reproduce locally

Requires Node 22+, Python 3.11+, FFmpeg, and `whisper-cli` (`brew install whisper-cpp`).

```bash
# Install Kokoro TTS in an isolated venv
python3 -m venv /tmp/hf_venv
/tmp/hf_venv/bin/pip install kokoro-onnx soundfile

# Regenerate narration (~30s on M-series Mac)
PATH=/tmp/hf_venv/bin:$PATH npx hyperframes tts audio/script.txt \
  --voice am_adam --output audio/narration.wav

# Transcribe (downloads ~465MB Whisper model on first run)
npx hyperframes transcribe audio/narration.wav

# Preview in browser
npm run dev
# → http://localhost:3002

# Lint / validate composition
npm run check

# Render to MP4 (~2 min on M-series Mac)
npm run render
```

## Decisions & trade-offs (case study)

### Why Hyperframes (vs. HeyGen avatar / phone selfie)

| Approach | Pros | Cons |
|---|---|---|
| HeyGen AI avatar | Quick, polished | Synthetic-me delivering "PM who builds with AI" is ironic in the wrong way |
| Phone selfie + iMovie | Most authentic | Doesn't demonstrate "AI builder" capability |
| **Hyperframes (chosen)** | Coded video = the case study; matches "PM who builds" thesis | Higher build complexity; no human face |

### Why the script is background-forward

Original draft led with AI projects. After review, restructured to lead with **7 years of payments experience** (Shaadi → Juspay → Paysecure) — AI work is supporting evidence in Scenes 4 and 5, not the lead. Reasoning: payments PM identity is the harder-to-fake signal; AI tooling is increasingly commodity.

### Why TTS instead of recording my own voice

For a portfolio video about being a PM who builds with AI tools, generating the voice with a local open-source model (Kokoro, 82M params, no API key) is part of the demo. v2 may swap in a real recording.

### Why a single generic video + per-company cover notes (not N targeted videos)

Targeting N companies would mean N × generation cost. A reusable evergreen video carries the "capability" signal; cover notes carry the "I researched your company" signal. Better unit economics, equal conversion.

## What's NOT in v1 (planned for v2)

- Synced word-level captions baked into the MP4 (Whisper transcript exists, just not yet wired in)
- 9:16 vertical re-render for LinkedIn / Instagram reels
- B-roll inserts (Calorie Estimator demo, portfolio scroll)
- Updated metrics after running the application loop

## Files

```
.
├── README.md                   # this file
├── index.html                  # root composition, mounts audio + graphics
├── compositions/
│   └── main-graphics.html      # 7-scene HTML + GSAP timeline
├── design.md                   # design system (Swiss Pulse)
├── audio/
│   ├── script.txt              # TTS input (phonetic spellings applied)
│   ├── script.md               # human-readable script + edit notes
│   └── narration.wav           # Kokoro TTS output
├── transcript.json             # Whisper word-level timestamps
├── renders/
│   └── video-resume_*.mp4      # rendered final video
├── package.json                # npm scripts (dev / check / render)
├── hyperframes.json            # framework config
├── meta.json                   # project metadata
├── CLAUDE.md                   # Claude Code project rules (Hyperframes guide)
└── AGENTS.md                   # multi-agent coordination guide
```

## Built by

[Rahul Agarwal](https://www.linkedin.com/in/rahul-agar/) — Product Manager · AI Builder · 7 years in fintech.

Hiring a PM for a payments or AI-forward team? [Portfolio](https://ai-portfolio-seven-drab.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rahul-agar/)
