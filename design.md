---
name: Rahul Agarwal Video Resume — Swiss Pulse
mood: clinical, precise, confident
canvas: dark
colors:
  bg: "#0a0f1f"
  surface: "#1e293b"
  primary: "#ffffff"
  muted: "#94a3b8"
  accent: "#3b82f6"
  accent-soft: "#1e3a8a"
  success: "#10b981"
typography:
  display:
    fontFamily: Inter
    fontSize: 9rem
    fontWeight: 900
    letterSpacing: "-0.04em"
  headline:
    fontFamily: Inter
    fontSize: 5.5rem
    fontWeight: 800
    letterSpacing: "-0.03em"
  stat:
    fontFamily: Inter
    fontSize: 11rem
    fontWeight: 900
    letterSpacing: "-0.05em"
  label:
    fontFamily: Inter
    fontSize: 1.5rem
    fontWeight: 600
    textTransform: uppercase
    letterSpacing: "0.2em"
  body:
    fontFamily: Inter
    fontSize: 2.25rem
    fontWeight: 500
motion:
  energy: high
  easing:
    entry: "expo.out"
    exit: "power4.in"
    ambient: "sine.inOut"
  duration:
    entry: 0.7
    hold: 1.5
    exit: 0.5
---

## Overview

Coded animated video resume for Rahul Agarwal — a Product Manager applying to AI-forward roles. Visual identity matches his portfolio site (dark slate canvas, blue accents). Swiss Pulse design tradition: high contrast, big numbers, clinical-precise typography. Numbers dominate. Background tells the story; AI work is supporting evidence.

## Colors

- **Background:** `#0a0f1f` — near-black with a navy tint (matches portfolio `bg-[#0f172a]`).
- **Primary text:** `#ffffff` — full white for headlines and stats.
- **Muted text:** `#94a3b8` — slate-400 for labels and supporting copy.
- **Accent:** `#3b82f6` — blue-500, same as portfolio site CTAs. Used for highlights, stat color, animated lines.
- **Surface:** `#1e293b` — slate-800, for cards/panels behind numbers.
- **Success/positive:** `#10b981` — used for positive deltas like "+15%", "2 weeks → 2 days".

## Typography

- **Display:** Inter 900 for the opening "Rahul Agarwal" hero.
- **Stat:** Inter 900 with tight letter-spacing for big numbers (300+, $3.4M, 99.9%).
- **Headline:** Inter 800 for company name reveals (Shaadi.com, Juspay, Paysecure).
- **Label:** Inter 600 uppercase tracked-out for section labels ("01 / Background", "02 / Numbers").
- **Body:** Inter 500 for sentence-level copy where used.

## Components

- **Stat block:** label above, giant number below, source line below number. Number is the focal point.
- **Company lockup:** Period + Company name + Role, top-aligned. Numbers stack below.
- **Index strip:** "01 / 02 / 03..." counter top-right. Animates between scenes.
- **Brand chip:** small pill labels for "Google Pay", "Apple Pay", "Crypto", etc. Slate background, white text, accent border.
- **Comparison strip:** "BEFORE: 2 weeks → AFTER: 2 days" for the LLM automation slide.

## Do's

- Big numbers. Always bigger than feels comfortable on screen.
- Anchor content to a grid edge — left-aligned hero, right-aligned data.
- Use the accent blue for ONE focal element per scene.
- Add ambient motion: subtle drift on background decoratives, breathing glow behind accent.
- Pre-stagger text reveals (word-by-word for the hook, line-by-line for body).

## Don'ts

- No gradient text. No cyan-on-dark. No purple-blue gradient backgrounds.
- No centered-and-floating layouts — anchor to edges.
- No pure black `#000` — always the tinted `#0a0f1f`.
- No identical card grids.
- No flat static decoratives. If it doesn't move, it doesn't earn its place.
- No emoji.

## Scene rhythm

7 scenes, ~85s total. Rhythm: fast-fast-HOLD-fast-fast-HOLD-CTA.

| # | Scene | Duration | Beat |
|---|---|---|---|
| 1 | Hook (name + hook line) | 10s | Energetic open |
| 2 | Shaadi.com (DAU lift) | 12s | Fast |
| 3 | Juspay (volume, uptime, RCAs) | 18s | HOLD — three big numbers |
| 4 | Paysecure (integrations, PRDs) | 15s | Fast |
| 5 | AI builder (Claude Vision, LLM auto, 9-week) | 17s | HOLD — three quick evidence beats |
| 6 | Cred line (IIT/IIM/7 yrs) | 8s | Fast |
| 7 | CTA (links + thanks) | 8s | Calm close |
