# CLAUDE.md — Afifudeen Excel Elite Community Sales Page

## Project Overview

Build a high-conversion sales page for **Afifudeen Excel Elite Community** — a Malaysian Excel coaching business selling online courses + live coaching.

**Creator:** Afifuddeen (@afifuddeen on Threads, 119K followers, verified)
**Product:** 3-tier Excel course packages (Basic → Premium → Elite Community)
**Payment:** onpay.my
**Platform:** Threads-first (organic), eventually Meta Ads

## 3-Tier Package Structure

| Package | Price | Target | Platform |
|---------|-------|--------|----------|
| **A: Basic Data Analytics** | RM19 | Beginner, student, intern | Telegram |
| **B: Premium Self-Learning** | RM97 | Office staff (Admin/HR/Finance) | Telegram + Premium Platform |
| **C: Excel Elite Community** | RM399 | Serious learner, executive, freelancer | All B content + Live Zoom + Coaching Group + Certificate |

## Target Audience (Malaysian)

- **Senior (31-44):** MASA & PRODUKTIVITI — nak coaching group, solve real work problems → Target RM399
- **Junior/Graduan (21-30):** DUIT & VALUE KERJAYA — nak templates & shortcuts survive probation → Target RM19/RM97
- **Pain points:** Buang masa manual Excel, tak naik gaji sebab skill stagnant, kena buat report lambat

## Your Task

### Before You Start: De-AI the Copy

**Read `ANTI-AI-RULES.md` FIRST.** Follow every rule — zero tolerance for AI fingerprints. Most important:
- **ZERO em dashes (—)** anywhere
- No "Jadi,", "Ini kerana,", "Bayangkan," section openers
- No "Adalah" as copula in BM
- Read out loud — if it sounds robotic, rewrite

### Phase 1: Refine Copywriting

Read the current latest copy at `copywriting-wireframe/sales-page-copywriting-v6.md`. Then create `copywriting-wireframe/sales-page-copywriting-v7.md` with improvements:

1. **Tone:** Professional casual BM — proper Malay with selective English. "Anda" not "kau". Target working professionals/career upgraders. NO rojak slang ("kat sini", "gile power", "bukan magic").
2. **Hook:** Must land in 3 seconds. Direct hook → spec-to-benefit bullets → checkmark benefits list → CTA
3. **Price anchoring:** Use HRDF RM1,900 / Miss Excel RM1,400 → Afifudeen RM399 comparison — this is the killer
4. **Objection handling:** Cover price, Mac/Windows, zero skill, refund, AND "Kenapa bukan YouTube free?"
5. **CTA strategy:** Graduated commitment — Pilih Pakej (low friction) → Tengok Preview (no commitment) → Beli RM19 (entry) → Sertai Elite RM399 (high ticket)
6. **Social proof:** Use 119K followers, named testimonials (even if placeholder names), real stats
7. **Urgency:** "20 slot Elite. Tutup bila penuh." — must be specific and real

### Phase 2: Build Wireframe/HTML

Create a production-ready single HTML file at `sales-page.html`:

**Tech:** Static HTML + CSS only. No frameworks. Mobile-first. WebP images.

**Sections (12 sections):**
1. Hero — Hook + 3 packages overview + primary CTA
2. Problem agitation — "Kenapa Excel skill = gaji stagnant"
3. Solution — Before vs After transformation
4. Package comparison — 3 columns, price anchoring
5. Why Afifudeen? — 119K followers, credentials
6. What's Inside Each Package — detailed breakdown
7. Preview/Demo — placeholder video area
8. Testimonials — 3 slots with photo placeholders
9. FAQ — 7 questions including "Kenapa bukan YouTube?"
10. Urgency — 20 slot + countdown
11. Money-back guarantee
12. Final CTA + footer

**Design rules:**
- Clean, modern, professional — NOT gaudy
- Mobile-first responsive
- Max-width 800px centered
- Colors: Dark navy (#1A1C1E) headings, dark orange (#C2410C) accents, white/light gray bg
- Buttons: 3-layer contrast (text ≠ button ≠ bg), width:auto fit-to-text
- CSS animations: fade-up sections, stagger cards. cubic-bezier(0.22, 1, 0.36, 1) easing, 1.0s duration. prefers-reduced-motion support.
- Font: System font stack (no Google Fonts to keep it fast)
- NO emoji in CTAs/buttons — use inline SVG icons if needed
- Lang: lang="ms"

**Deploy:** When HTML is ready, this will be deployed to Cloudflare Pages via GitHub.

## Key Competitors (for reference)

- Miss Excel (US) — RM1,400, 2M+ followers, TikTok-first
- Excel with Ama (MY) — RM50-150, YouTube
- MyExcel Online (MY) — RM99-299, website
- Udemy Excel courses — RM50-100

## Files in this folder

- `Master Plan Monetisasi Skill Excel.md` — Full blueprint: packages, audience, strategy
- `research-excel-value.md` — Why Excel matters, salary data, pain points
- `research-competitors.md` — 10 competitors analyzed with pricing
- `miss-excel-analysis/` — Deep-dive Miss Excel landing page analysis
- `copywriting-wireframe/conversion-audit-v1.md` — Scorecard (85/100), strengths, gaps
- `copywriting-wireframe/sales-page-copywriting-v1.md` through `v6.md` — Copy iterations
- `copywriting-wireframe/sales-page-wireframe-v1.excalidraw` — Visual wireframe

## Output

1. `copywriting-wireframe/sales-page-copywriting-v7.md` — Refined copy
2. `sales-page.html` — Complete single-file sales page ready to deploy
