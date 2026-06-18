---
page: Afifudeen Excel Elite Community — Sales Page
url: /
goal: Direct purchase conversion — Meta Ads traffic → onpay.my checkout
last-updated: 2026-06-18
status: ready-for-design
font: Montserrat (all weights)
---

---

# DESIGN SYSTEM & GUIDELINES
> Read this section before touching any section below.

---

## TYPOGRAPHY — MONTSERRAT ONLY

All text uses **Montserrat** (Google Fonts). No fallback allowed for brand consistency.

```
Font Import:
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap');
font-family: 'Montserrat', sans-serif;
```

| Role | Weight | Size (Desktop) | Size (Mobile) | Transform |
|---|---|---|---|---|
| H1 Hero | 900 (Black) | 48–56px | 32–36px | NONE |
| H2 Section Title | 800 (ExtraBold) | 36–40px | 26–30px | NONE |
| H3 Subsection | 700 (Bold) | 24–28px | 20–22px | NONE |
| H4 Card Title | 700 (Bold) | 18–20px | 16–18px | NONE |
| Body / Paragraph | 400 (Regular) | 16–18px | 15–16px | NONE |
| Body Emphasis | 600 (SemiBold) | 16–18px | 15–16px | NONE |
| Label / Badge | 700 (Bold) | 11–13px | 10–12px | UPPERCASE |
| Button text | 700 (Bold) | 15–16px | 14–15px | UPPERCASE |
| Price large | 900 (Black) | 40–48px | 32–36px | NONE |
| Price strikethrough | 500 (Medium) | 20px | 18px | NONE |
| Caption / Fine print | 400 (Regular) | 13px | 12px | NONE |

**Line height rules:**
- H1–H2: 1.1–1.2 (tight — headlines breathe with space ABOVE/BELOW, not inside)
- Body: 1.65–1.75 (comfortable reading)
- Button: 1.0 (single line, controlled by padding)

**Letter spacing:**
- Labels/Badges/Button text: +0.08em to +0.12em
- Headlines: -0.01em to -0.02em (slightly tighter for impact)
- Body: 0 (default)

---

## COLOUR SYSTEM

```
Primary:
  --navy:       #1A1C1E   (headings, dark backgrounds)
  --navy-soft:  #2C2F33   (card backgrounds on dark sections)
  --orange:     #C2410C   (CTA buttons, accents, price highlights)
  --orange-hover: #9A3A0A (button hover state)

Neutral:
  --white:      #FFFFFF
  --grey-light: #F5F5F5   (alternating section background)
  --grey-mid:   #E5E5E5   (borders, dividers)
  --grey-text:  #6B7280   (secondary body text, captions)

Semantic:
  --green:      #16A34A   (checkmarks, trust badges, guarantee)
  --gold:       #D97706   (star ratings)
  --red-urgent: #DC2626   (urgency text, slot countdown)
```

**3-layer button contrast rule (non-negotiable):**
- Primary CTA: `background: #C2410C` / `text: #FFFFFF` / `page-bg: white or light grey`
- Secondary CTA: `background: transparent` / `border: 2px #C2410C` / `text: #C2410C` / `page-bg: white`
- On dark bg: `background: #FFFFFF` / `text: #C2410C` / `page-bg: #1A1C1E`

---

## SPACING SYSTEM (8px base grid)

```
--space-4:   4px    (inline gap, icon-to-text)
--space-8:   8px    (tight: badge padding, small gaps)
--space-12:  12px   (button vertical padding)
--space-16:  16px   (base unit: list item gap, form field gap)
--space-24:  24px   (between related elements in same block)
--space-32:  32px   (between blocks within a section)
--space-48:  48px   (section internal top/bottom padding)
--space-64:  64px   (section-to-section gap — desktop)
--space-80:  80px   (major section padding — desktop hero)
--space-40:  40px   (section-to-section gap — mobile)
```

**Section padding rules:**
- Desktop: `padding-top: 80px; padding-bottom: 80px`
- Mobile: `padding-top: 48px; padding-bottom: 48px`
- Container max-width: `800px`, centered with `margin: 0 auto`
- Side padding: Desktop `32px`, Mobile `20px`

---

## LAYOUT GRID

```
Desktop (≥768px):
  Max-width: 800px
  Center: margin auto
  Side padding: 32px
  Columns: 12 (1fr each, gap 24px)

Mobile (<768px):
  Width: 100%
  Side padding: 20px
  Single column always
  Exception: 2-col allowed only for price comparison badges (50/50)
```

---

## BUTTON RULES

```
Width: fit-content (auto) — never full-width on desktop
Mobile exception: Primary CTA only = 100% width on mobile (easier tap)
Height: controlled by padding only — no fixed height
Padding: 14px 28px (desktop) / 12px 24px (mobile)
Border-radius: 6px (subtle, professional — not pill, not sharp)
Text: Montserrat 700 UPPERCASE, letter-spacing: +0.08em
Min-width: 160px (prevent too-short buttons)
Gap between two side-by-side buttons: 16px
```

**Button hierarchy per section (max 2 CTAs visible at once):**
- 1 primary (solid orange) + 1 secondary (outline) — never 2 solid in same row

---

## ANIMATIONS

All animations use `cubic-bezier(0.22, 1, 0.36, 1)` easing, duration `0.9s–1.0s`.
Trigger: `IntersectionObserver` — animate when section enters viewport (not on load).

```
Fade-up (default for most sections):
  Initial: opacity: 0; transform: translateY(32px)
  Final: opacity: 1; transform: translateY(0)

Stagger cards (package cards, testimonials, FAQ items):
  Each card: delay += 0.12s (0s, 0.12s, 0.24s, ...)

Hero headline:
  Word-by-word fade-up, stagger 0.06s per word

Stats bar numbers:
  Count-up animation — from 0 to final value, 1.5s duration

Package thumbnail:
  Scale-up: Initial scale(0.95) → Final scale(1.0) with opacity fade

Promo bar:
  Slide-down from top: translateY(-100%) → translateY(0)

Guarantee badge:
  Pulse once on entry: scale(1) → scale(1.05) → scale(1)

prefers-reduced-motion:
  @media (prefers-reduced-motion: reduce) { all animations: none }
```

---

## IMAGE PLACEHOLDERS — WHAT TO PREPARE

| Placeholder ID | Description | Size (px) | Format | Priority |
|---|---|---|---|---|
| `[IMG_HERO_AFIFUDEEN]` | Photo/shot of Afifudeen — professional, confident | 600×600 | WebP | HIGH |
| `[IMG_PKG_BASIC_THUMB]` | Thumbnail for Basic package — flat design, green/teal | 400×300 | WebP | HIGH |
| `[IMG_PKG_PREMIUM_THUMB]` | Thumbnail for Premium package — flat design, blue | 400×300 | WebP | HIGH |
| `[IMG_PKG_ELITE_THUMB]` | Thumbnail for Elite package — flat design, gold/orange | 400×300 | WebP | HIGH |
| `[IMG_TESTIMONIAL_1]` | Azlan's photo or WhatsApp screenshot | 80×80 (avatar) | WebP | MED |
| `[IMG_TESTIMONIAL_2]` | Fatin's photo or WhatsApp screenshot | 80×80 (avatar) | WebP | MED |
| `[IMG_TESTIMONIAL_3]` | Amin's photo or WhatsApp screenshot | 80×80 (avatar) | WebP | MED |
| `[IMG_TESTIMONIAL_WA_1]` | Real WA chat screenshot testimonial 1 | 360×640 | WebP | HIGH |
| `[IMG_TESTIMONIAL_WA_2]` | Real WA chat screenshot testimonial 2 | 360×640 | WebP | HIGH |
| `[IMG_GUARANTEE_BADGE]` | Jaminan Wang Balik 7 Hari badge — circular seal design | 160×160 | WebP/SVG | MED |
| `[IMG_THREADS_SCREENSHOT]` | Screenshot of Afifudeen's Threads 119K followers | 400×300 | WebP | MED |
| `[VIDEO_PREVIEW]` | 60-second before/after demo — Afifudeen doing automation | Embed | YouTube/MP4 | HIGH |

**Package thumbnail art direction:**
- Basic (`[IMG_PKG_BASIC_THUMB]`): Clean minimal — icon of spreadsheet + "RM19" bold. Teal background (#0891B2). White text.
- Premium (`[IMG_PKG_PREMIUM_THUMB]`): Slightly elevated — icon of dashboard/chart. Navy background (#1A1C1E). Gradient accent.
- Elite (`[IMG_PKG_ELITE_THUMB]`): Premium feel — icon of trophy/star + person. Orange gradient background (#C2410C → #9A3A0A). White text. Crown/star element top-right.

---

## CONTENT ALIGNMENT RULES

```
Hero section:
  Desktop: Left-aligned text (max 560px), image right
  Mobile: Center-aligned text, image hidden or below fold

Section titles (H2):
  Desktop: Center-aligned, max-width 640px, centered
  Mobile: Center-aligned

Body paragraphs under H2:
  Desktop: Center-aligned, max-width 600px, centered
  Mobile: Left-aligned (easier to read on narrow screens)

Package cards:
  Desktop: 3 columns, content left-aligned inside each card
  Mobile: Single column, content left-aligned

Testimonials:
  Desktop: 2 columns (or 1 column centered wide)
  Mobile: Single column

CTA buttons:
  Desktop: Horizontal row, centered
  Mobile: Stack vertically, primary full-width first
  
Price display inside cards:
  Always left-aligned within the card
  Price label above price number (vertical stack)

FAQ items:
  Left-aligned, full width
  Question: 700 bold, Answer: 400 regular, indented 16px left
```

---
---

# WIREFRAME — SECTION BY SECTION

---

## ⓪ STICKY PROMO BAR
> layout: full-width
> bg: orange (#C2410C)
> notes: Sticky — stays at top on scroll. Hides when user scrolls past fold 50%. Auto-show countdown or date.

```
[ Intake Julai 2026 — 20 slot Elite sahaja. Daftar sebelum penuh. ]
                    [BTN-SEC: "Daftar Sekarang →"]
```

→ Text: Montserrat 700, 13px, UPPERCASE, white, letter-spacing +0.1em
→ Centered horizontally. Mobile: text only, button hidden if <360px
→ ANIMATION: slide-down from top on page load, 0.4s
→ convert: div.promo-bar.sticky > span.promo-text + a.promo-cta

---

## ① NAVIGATION
> layout: full-width
> bg: white, border-bottom: 1px solid #E5E5E5
> notes: Sticky nav. Hides on scroll down, reappears on scroll up.

```
DESKTOP:
[ LOGO: "Afifudeen" (Montserrat 800) ] .......... [ Pakej | Testimoni | FAQ ] [ BTN: "Daftar →" ]

MOBILE:
[ LOGO: "Afifudeen" ]                              [ ☰ HAMBURGER MENU ]
```

→ Logo: dark navy text, 20px
→ Nav links: 14px, Montserrat 600, grey-text, hover: orange
→ CTA button: solid orange, small (padding 10px 20px)
→ Mobile: hamburger opens overlay menu, full screen
→ convert: nav.sticky > div.nav-inner.flex-between > [logo + links + cta]

---

## ① HERO
> layout: 2-col (copy left 60%, image right 40%)
> bg: white
> notes: Everything above fold on desktop AND mobile. Price entry point visible. Primary CTA above fold.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│  [BADGE: "119K+ Followers · Verified · Intake Julai 2026"]           │
│                                                    [IMG_HERO_AFIFUDEEN] │
│  H1: Kerja Excel 5 Jam.                           ┌──────────────┐   │
│      Pelajar Kami Siap                            │              │   │
│      Dalam 5 Minit.                               │   600×600    │   │
│                                                   │   WebP photo │   │
│  BODY: Ramai pekerja hanya guna 5–10%...          │              │   │
│        ...boleh siap dalam minit.                 └──────────────┘   │
│                                                                       │
│  [BTN: "Pilih Pakej Anda"] [BTN-SEC: "Tengok Preview Dulu"]          │
│                                                                       │
│  ──────────────────────────────────────────────────                   │
│  119K+ Followers  |  Coaching Group  |  Lifetime Access               │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
┌─────────────────────────┐
│ [BADGE: 119K+...]       │
│                         │
│ H1: Kerja Excel 5 Jam.  │
│ Pelajar Kami Siap       │
│ Dalam 5 Minit.          │
│                         │
│ BODY: short 2-line...   │
│                         │
│ [BTN: "Pilih Pakej"]    │  ← full width
│ [BTN-SEC: "Preview"]    │  ← full width
│                         │
│ 119K+ | Coaching | Life │
└─────────────────────────┘
```

→ Badge: Montserrat 700 12px UPPERCASE, orange text, bg: light orange tint (#FFF7ED), border: 1px orange, border-radius 4px, padding 6px 12px
→ H1: Montserrat 900, 48px desktop / 32px mobile, navy, line-height 1.1
→ H1 highlight "5 Minit": color orange (#C2410C)
→ Body: 17px, Montserrat 400, grey-text (#6B7280), max-width 480px
→ Stats bar: Montserrat 600, 14px, grey-mid border-top, padding-top 24px
→ ANIMATION: Badge fade-in 0s → H1 word-by-word 0.1s → Body 0.5s → Buttons 0.7s → Stats 0.9s
→ IMG: circle crop or soft rectangular, drop shadow
→ Mobile: image hidden entirely (show in Section ④ Why Afifudeen instead)
→ convert: section.hero > div.hero-inner.grid-2 > [div.hero-copy + div.hero-img]

---

## ② UNTUK SIAPA? (Audience Segmentation)
> layout: 3-col cards
> bg: grey-light (#F5F5F5)
> notes: 3 audience personas as cards. Visitor self-selects. Each card links to relevant package.

```
DESKTOP:
┌────────────────────────────────────────────────────────────────────┐
│                                                                      │
│          H2: Untuk Siapa Pakej Ini?                                  │
│                                                                      │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐            │
│  │ [ICON: grad] │   │ [ICON: chart]│   │ [ICON: mgr]  │            │
│  │              │   │              │   │              │            │
│  │ Baru Kerja   │   │ Nak Naik     │   │ Profesional  │            │
│  │ / Fresh Grad │   │ Pangkat      │   │ Data Besar   │            │
│  │              │   │              │   │              │            │
│  │ Survive      │   │ Naikkan      │   │ Automasikan  │            │
│  │ probation,   │   │ output,      │   │ kerja 3 jam  │            │
│  │ standout di  │   │ bos perasan  │   │ jadi 5 minit │            │
│  │ temuduga     │   │              │   │              │            │
│  │              │   │              │   │              │            │
│  │ → RM19/RM97  │   │ → RM97/RM399 │   │ → RM399      │            │
│  └──────────────┘   └──────────────┘   └──────────────┘            │
│                                                                      │
└────────────────────────────────────────────────────────────────────┘

MOBILE:
┌─────────────────────────┐
│ H2: Untuk Siapa?        │
│                         │
│ ┌─────────────────────┐ │
│ │ [ICON] Baru Kerja   │ │
│ │ ...                 │ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ [ICON] Nak Naik...  │ │
│ └─────────────────────┘ │
│ ┌─────────────────────┐ │
│ │ [ICON] Profesional  │ │
│ └─────────────────────┘ │
└─────────────────────────┘
```

→ Cards: bg white, border-radius 8px, padding 28px 24px, box-shadow subtle (0 2px 12px rgba(0,0,0,0.07))
→ Icon: inline SVG, 40×40px, orange stroke
→ Card title (H4): Montserrat 700, 18px, navy
→ Body: 15px, Montserrat 400, grey-text
→ Price tag at bottom: Montserrat 700, orange, 14px UPPERCASE
→ ANIMATION: stagger cards — 0s, 0.12s, 0.24s fade-up
→ Mobile: single column stack, cards full width
→ convert: section.audience > div.grid-3 > [3× article.audience-card]

---

## ③ MASALAH (Pain Agitation)
> layout: full-width, centered content
> bg: dark (#1A1C1E)
> notes: Dark section = emotional contrast. 3 pain scenarios + 3 aspiration scenarios (Before/After).

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│ [dark background]                                                     │
│                                                                       │
│           H2: Ini Yang Berlaku Bila Skill Tidak Dinaiktaraf          │
│                                                                       │
│  ┌─────────────────────┐  ┌─────────────────────┐                   │
│  │ PAIN 1              │  │ PAIN 2              │                   │
│  │ Setiap minggu,      │  │ Sudah bertahun...   │                   │
│  │ benda yang sama.    │  │ naik pangkat?       │                   │
│  │ Salin. Tampal.      │  │ Orang lain.         │                   │
│  │ Format. Hantar.     │  │                     │                   │
│  └─────────────────────┘  └─────────────────────┘                   │
│                                                                       │
│  ┌─────────────────────────────────────────────┐                     │
│  │ PAIN 3                                      │                     │
│  │ Resume: "Saya mahir." Interview: "Tunjuk."  │                     │
│  │ Jantung berdegup kencang.                   │                     │
│  └─────────────────────────────────────────────┘                     │
│                                                                       │
│  ─────────── Sekarang Bayangkan... ───────────                        │
│                                                                       │
│  [ASPIRATION 1]  [ASPIRATION 2]  [ASPIRATION 3]                      │
│  Laporan siap    Temuduga —      Anda jadi                           │
│  pukul 5 ptg.    dapat offer     "orang yang                         │
│  Bos impressed.  lebih tinggi.   tahu".                              │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Single column stack. Pain cards full width.
Aspiration cards: 1-column, icon above text.
```

→ Section bg: #1A1C1E. All text: white
→ H2: Montserrat 800, white, center
→ Pain cards: bg #2C2F33, border-left 3px solid #C2410C, padding 24px, border-radius 6px
→ Divider "Sekarang Bayangkan...": Montserrat 700, orange, center, with thin grey lines either side
→ Aspiration cards: bg transparent, border 1px solid #3A3D42, padding 24px, border-radius 6px
→ Aspiration icon: inline SVG, 32px, orange
→ ANIMATION: pain cards fade-up, aspiration cards fade-up with stagger
→ convert: section.pain.dark > [div.pain-grid + div.aspiration-grid]

---

## ④ KENAPA AFIFUDEEN? (Trust / Credentials)
> layout: 2-col (stats left, image right) then full-width feature list
> bg: white
> notes: Build authority. 119K is the hero number. Photo goes here (mobile too).

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│  H2: Kenapa Belajar Dengan Afifudeen?                                 │
│                                                                       │
│  ┌────────────────────────────┐   ┌──────────────────────────┐      │
│  │ STAT: 119,000+             │   │ [IMG_THREADS_SCREENSHOT] │      │
│  │ Followers di Threads       │   │ OR [IMG_HERO_AFIFUDEEN]  │      │
│  │                            │   │ 400×300 WebP             │      │
│  │ STAT: 1,000+ Pelajar       │   │                          │      │
│  │                            │   │                          │      │
│  │ STAT: 7 Hari Refund        │   └──────────────────────────┘      │
│  │                            │                                      │
│  │ STAT: Intake Aktif 2026    │                                      │
│  └────────────────────────────┘                                      │
│                                                                       │
│  ──── 5 Kelebihan ─────────────────────────────────────────────────  │
│  ✓ Afifudeen sendiri mengajar — bukan asisten                        │
│  ✓ Belajar ikut tahap sendiri — tiada lompatan                       │
│  ✓ Komuniti aktif — tanya, dapat jawapan                             │
│  ✓ Akses seumur hidup — update percuma                               │
│  ✓ Situasi kerja sebenar — guna terus esok                           │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Stats 2×2 grid (50/50).
Image below stats.
Feature list: single column.
```

→ Stat numbers: Montserrat 900, 40px, orange
→ Stat labels: Montserrat 600, 14px, grey-text
→ ANIMATION: stat numbers = count-up animation, 1.5s
→ Checkmarks: inline SVG, green (#16A34A), 20px
→ Feature text: Montserrat 600, 16px, navy
→ convert: section.why > [div.stats-grid + div.trust-image + ul.features]

---

## ⑤ PAKEJ (Package Comparison — CORE CONVERSION SECTION)
> layout: 3-col cards
> bg: grey-light (#F5F5F5)
> notes: MOST IMPORTANT SECTION. Elite card is visually elevated (scale, shadow, badge). Each card has package thumbnail. Price anchoring table below.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│   H2: Pilih Tahap Anda                                                │
│   Body: Semua pakej beri akses seumur hidup.                         │
│                                                                       │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐           │
│  │              │  │  [★ POPULAR ★]   │  │              │           │  ← badge on Elite only
│  │[PKG_BASIC    │  │[PKG_ELITE        │  │[PKG_PREMIUM  │           │
│  │ _THUMB]      │  │ _THUMB]          │  │ _THUMB]      │           │  ← 400×300 thumbnail
│  │ 400×300 teal │  │ 400×300 orange   │  │ 400×300 navy │           │
│  │              │  │                  │  │              │           │
│  │ BASIC        │  │ ELITE ⭐          │  │ PREMIUM      │           │
│  │ Data Analytics│  │ Community        │  │ Self-Learning│           │
│  │              │  │                  │  │              │           │
│  │ RM 19        │  │ RM 399           │  │ RM 97        │           │
│  │              │  │                  │  │              │           │
│  │ ✓ Item 1    │  │ ✓ Semua Basic   │  │ ✓ Semua Asas│           │
│  │ ✓ Item 2    │  │ ✓ Semua Premium │  │ ✓ Item 1    │           │
│  │ ✓ Item 3    │  │ ✓ Live class    │  │ ✓ Item 2    │           │
│  │             │  │ ✓ Coaching group│  │ ✓ Item 3    │           │
│  │             │  │ ✓ 1-on-1        │  │             │           │
│  │             │  │ ✓ Sijil         │  │             │           │
│  │             │  │                  │  │             │           │
│  │[BTN: RM19]  │  │[BTN: RM399]     │  │[BTN: RM97]  │           │
│  └──────────────┘  └──────────────────┘  └──────────────┘           │
│                      ↑ Scale 1.03, elevated shadow, border orange    │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ PRICE ANCHORING TABLE                                         │   │
│  │ Kursus HRDF 2 hari    RM1,900   ← strikethrough              │   │
│  │ Miss Excel online      RM1,400   ← strikethrough              │   │
│  │ Elite Afifudeen        RM399    ← bold orange                 │   │
│  │ Jimat lebih RM1,000 + bimbingan aktif + akses seumur hidup   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Order: Elite FIRST, then Premium, then Basic (highest-value lead).
All cards single column, full width.
Thumbnail 100% width, height auto.
Price anchoring table: 3 rows, 2 cols (name | price).
```

→ Card order desktop: Basic | Elite (center, elevated) | Premium
→ Card order mobile: Elite first (highest intent top of list)
→ Elite card: border 2px solid #C2410C, transform scale(1.03), box-shadow 0 8px 32px rgba(194,65,12,0.18), bg white
→ "★ POPULAR ★" badge: bg #C2410C, white text, Montserrat 700 12px, positioned absolute top-center
→ Thumbnail: full-width within card, border-radius 6px 6px 0 0 (top corners)
→ Package name: Montserrat 800, 18px, navy, UPPERCASE
→ Price: Montserrat 900, 40px, orange — "RM" in 24px, number in 40px
→ Checklist items: Montserrat 500, 14px — ✓ in green SVG
→ Anchoring table: bg #FFF7ED (light orange tint), border 1px #FDE8D8, padding 20px 24px
→ Strikethrough prices: Montserrat 500, grey-text, text-decoration line-through
→ ANIMATION: 3 cards stagger fade-up (0s, 0.12s, 0.24s), anchoring table slides up 0.36s
→ convert: section.packages > [div.packages-grid.grid-3 + div.price-anchor]

---

## ⑥ APA DALAM SETIAP PAKEJ (Detailed Breakdown)
> layout: tabbed or accordion — 3 tabs (Basic / Premium / Elite)
> bg: white
> notes: Users can drill into each package content. Default tab = Elite. Placeholder awaiting module content from Afifudeen.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│   H2: Apa Yang Anda Pelajari                                          │
│                                                                       │
│   [TAB: BASIC]  [TAB: PREMIUM]  [TAB: ELITE ★]  ← default active    │
│   ─────────────────────────────────────────────                       │
│                                                                       │
│   TAB CONTENT (Elite default):                                        │
│   [PLACEHOLDER: MODULE LIST DARI AFIFUDEEN]                           │
│                                                                       │
│   GRID-2:                                                             │
│   ✓ Module 1    ✓ Module 5                                            │
│   ✓ Module 2    ✓ Module 6                                            │
│   ✓ Module 3    ✓ Module 7                                            │
│   ✓ Module 4    ✓ Module 8                                            │
│                                                                       │
│   [BTN: "Sertai Elite — RM399"]                                       │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Tabs replaced with accordion (expand/collapse per package).
Checklist: single column.
```

→ Tab bar: Montserrat 700, 14px. Active tab: orange underline 3px, navy text. Inactive: grey-text
→ Checklist grid: 2-col desktop, 1-col mobile
→ ✓ SVG green, module text Montserrat 500, 15px, navy
→ PLACEHOLDER: `[MODUL_BASIC_LIST]`, `[MODUL_PREMIUM_LIST]`, `[MODUL_ELITE_LIST]` — Afifudeen to fill
→ ANIMATION: tab switch — fade in, 0.2s
→ convert: section.curriculum > div.tabs > [nav.tab-nav + div.tab-panels]

---

## ⑦ VIDEO PREVIEW / DEMO
> layout: full-width centered
> bg: dark (#1A1C1E)
> notes: 60-second before/after Excel automation video. Highest-converting element. Placeholder until recorded.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│ [dark background]                                                     │
│                                                                       │
│           H2: Tengok Sendiri. 5 Jam → 5 Minit.                       │
│           Body: Demo sebenar oleh Afifudeen — bukan slaid.           │
│                                                                       │
│   ┌───────────────────────────────────────────────────────────┐     │
│   │                                                             │     │
│   │            [VIDEO_PREVIEW]                                  │     │
│   │      Embed YouTube / MP4 — 16:9 ratio                      │     │
│   │      560×315 (desktop), 100% width (mobile)                │     │
│   │                                                             │     │
│   │  [▶ PLAY BUTTON — centered overlay]                        │     │
│   │                                                             │     │
│   └───────────────────────────────────────────────────────────┘     │
│                                                                       │
│           [BTN (white bg, orange text): "Mula Selepas Tonton"]       │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Video 100% width, 16:9 aspect ratio maintained.
Button full width below video.
```

→ Video container: border-radius 8px, overflow hidden, box-shadow 0 8px 40px rgba(0,0,0,0.4)
→ Placeholder (before video ready): dark bg with [IMG_PKG_ELITE_THUMB] as poster + play icon overlay
→ Play button: 64px circle, white bg, orange triangle, box-shadow
→ On dark bg button: bg white, text orange, border none
→ ANIMATION: play button pulse on entry (scale 1 → 1.06 → 1, once)
→ convert: section.demo.dark > div.demo-inner > [h2 + p + div.video-wrapper + a.cta]

---

## ⑧ TESTIMONI
> layout: 2-col grid (testimonial cards) + WA screenshot strip
> bg: grey-light (#F5F5F5)
> notes: Text testimonials + WA screenshot images. Most important trust signal.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│   H2: Apa Kata Pelajar Kami                                           │
│                                                                       │
│  ┌──────────────────────────┐  ┌──────────────────────────┐         │
│  │ [IMG_TESTIMONIAL_1] ★★★★★│  │ [IMG_TESTIMONIAL_2] ★★★★★│         │
│  │                          │  │                          │         │
│  │ "Dulu Jumaat balik       │  │ "Temuduga, tunjuk        │         │
│  │ malam sebab laporan      │  │ portfolio. Dapat offer   │         │
│  │ manual..."               │  │ 20% lebih tinggi."       │         │
│  │                          │  │                          │         │
│  │ Azlan, 36                │  │ Fatin, 23                │         │
│  │ Pengurus Operasi         │  │ Fresh Grad               │         │
│  └──────────────────────────┘  └──────────────────────────┘         │
│                                                                       │
│  ┌──────────────────────────┐  ┌──────────────────────────┐         │
│  │ [IMG_TESTIMONIAL_3] ★★★★★│  │ ★★★★★                    │         │
│  │                          │  │                          │         │
│  │ "Mula dengan RM19.       │  │ "15 tahun kerja, ingat   │         │
│  │ Seminggu kemudian        │  │ dah tahu semua. Banyak   │         │
│  │ upgrade..."              │  │ benda baru buka mata."   │         │
│  │                          │  │                          │         │
│  │ Amin, 29                 │  │ Norman, 45               │         │
│  │ Eksekutif HR             │  │ Pengurus Kanan           │         │
│  └──────────────────────────┘  └──────────────────────────┘         │
│                                                                       │
│  ── Tangkapan Skrin WhatsApp ─────────────────────────────────       │
│  [IMG_TESTIMONIAL_WA_1]    [IMG_TESTIMONIAL_WA_2]                    │
│  360×640 each, cropped to key message area                           │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Single column. WA screenshots: horizontal scroll strip (overflow-x auto).
```

→ Testimonial cards: bg white, border-radius 8px, padding 24px, box-shadow subtle
→ Avatar: 48×48 circle, Montserrat 700 initials if no photo
→ Stars: ★ in gold (#D97706), 16px
→ Quote: Montserrat 400, 15px, italic, navy
→ Name: Montserrat 700, 14px, navy
→ Role: Montserrat 500, 12px, grey-text
→ WA screenshots: rounded 12px, subtle shadow, slight rotation ±2° for authenticity feel
→ ANIMATION: cards stagger 0.12s each, WA screenshots fade-in 0.2s delay
→ convert: section.testimonials > [div.testimonials-grid.grid-2 + div.wa-screenshots]

---

## ⑨ FAQ
> layout: accordion, full-width
> bg: white
> notes: 8 questions. Include "Kenapa bukan YouTube?" as FAQ #7. Expandable — one open at a time.

```
DESKTOP & MOBILE (same structure):
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│   H2: Soalan Lazim                                                    │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Saya betul-betul tiada pengalaman. Boleh?           [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Saya sudah biasa guna. Mana pakej sesuai?           [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Saya guna Mac. Boleh?                               [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Boleh tanya masalah kerja sebenar?                  [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Berapa lama sebelum nampak hasil?                   [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Kenapa RM399? Mahal tidak?                          [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Kenapa tidak belajar dari YouTube sahaja?           [+]  │    │ ← KEY OBJECTION
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ Q: Kalau tidak puas hati?                              [+]  │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

→ Accordion item: border-bottom 1px solid #E5E5E5, padding 20px 0
→ Question: Montserrat 700, 16px, navy
→ [+] icon: inline SVG, rotates 45° when open, transition 0.2s
→ Answer: Montserrat 400, 15px, grey-text, padding 12px 0 0 0, slide-down animation 0.25s
→ JSON-LD schema FAQPage to be added for Google rich results
→ ANIMATION: each item fades in on scroll, stagger 0.08s
→ convert: section.faq > div.faq-inner > ACCORDION[8 items]

---

## ⑩ URGENCY
> layout: full-width centered, bold typography
> bg: dark (#1A1C1E)
> notes: Slot countdown. Real scarcity (20 slots Elite). Intake date. No fake timers.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│ [dark background]                                                     │
│                                                                       │
│   LABEL: "INTAKE JULAI 2026"                                          │
│                                                                       │
│   H2: 20 Slot Elite Sahaja.                                           │
│       Tutup Bila Penuh.                                               │
│                                                                       │
│   Body: Harga semasa tidak dijamin kekal.                             │
│         Bila penuh — pendaftaran ditutup.                             │
│                                                                       │
│   ┌──────────────────────────────────────────────────────────┐      │
│   │  SLOT COUNTER: "XX slot masih ada"                        │      │
│   │  [PLACEHOLDER: update manually or via JS]                 │      │
│   └──────────────────────────────────────────────────────────┘      │
│                                                                       │
│   [BTN (white bg, orange text): "Daftar Sekarang — Sebelum Penuh"]   │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE: Same. Button full width.
```

→ Label: Montserrat 700, 12px, UPPERCASE, orange, letter-spacing +0.12em
→ H2: Montserrat 900, 40px desktop / 28px mobile, white
→ Slot counter: bg #2C2F33, border 1px solid #C2410C, padding 16px 24px, border-radius 6px
→ Counter text: Montserrat 800, 28px, red-urgent (#DC2626) for the number
→ `[SLOT_COUNT]` = placeholder to be updated manually
→ ANIMATION: H2 fade-up, counter box slides up 0.2s delay
→ convert: section.urgency.dark > div.urgency-inner.text-center

---

## ⑪ JAMINAN (Guarantee)
> layout: full-width centered
> bg: white
> notes: Trust closer. Simple, bold. Guarantee badge prominent.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│                                                                       │
│  ┌─────────────┐                                                      │
│  │[IMG_GUARANTEE│  H3: Cuba 7 Hari. Tiada Risiko.                    │
│  │ _BADGE]     │                                                      │
│  │ 160×160     │  Body: Kalau tidak nampak nilai dalam 7 hari         │
│  └─────────────┘  pertama — minta balik wang Anda, penuh,            │
│                   tanpa soalan.                                       │
│                                                                       │
│                   "Belum ada seorang pun yang minta."                │
│                   — Afifudeen                                         │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
Badge centered above text. Text below, centered.
```

→ Layout: flex row (badge left, text right) desktop / column center mobile
→ Badge: [IMG_GUARANTEE_BADGE] or inline SVG circular seal, 160px
→ H3: Montserrat 700, 24px, navy
→ Body: Montserrat 400, 16px, grey-text
→ Quote line: Montserrat 600, italic, navy, border-left 3px orange, padding-left 16px
→ ANIMATION: guarantee badge pulse once (scale 1 → 1.05 → 1)
→ convert: section.guarantee > div.guarantee-inner.flex-row

---

## ⑫ FINAL CTA + FOOTER
> layout: full-width centered
> bg: gradient (navy → dark) or solid orange strip then footer
> notes: Last chance. Repeat hero headline. 3 trust badges. Clean footer.

```
DESKTOP:
┌─────────────────────────────────────────────────────────────────────┐
│ [dark/orange gradient background]                                     │
│                                                                       │
│   H2: Kerja Excel 5 Jam.                                              │
│       Pelajar Kami Siap Dalam 5 Minit.                               │
│                                                                       │
│   Body: Ribuan pelajar sudah melalui perjalanan ini.                 │
│         Ini giliran Anda.                                             │
│                                                                       │
│   [BTN (white bg, orange text): "Pilih Pakej & Mula Hari Ini"]       │
│                                                                       │
│   7 Hari Refund  |  119K+ Followers  |  Lifetime Access              │
│                                                                       │
│ ──────────────────────────────────────────────────────────────────── │
│                       FOOTER                                          │
│                                                                       │
│  Logo Afifudeen          Pakej | FAQ | Hubungi Kami                  │
│                          m.hamiddihurairi@gmail.com                  │
│  [WHATSAPP LINK]                                                      │
│                                                                       │
│  © 2026 Afifudeen Excel Elite Community                               │
│  Pembayaran melalui onpay.my                                          │
└─────────────────────────────────────────────────────────────────────┘

MOBILE:
CTA full width.
Trust badges: 1 per line or 3 in a row (reduce font to 12px).
Footer: single column.
```

→ CTA section: bg linear-gradient(135deg, #1A1C1E 0%, #2C1A12 100%)
→ H2: Montserrat 900, 40px, white. "5 Minit" in orange
→ Trust badge row: Montserrat 600, 13px, white, separated by | divider in grey
→ Footer: bg #111314, padding 48px 32px, Montserrat 400, 14px, grey-text
→ Footer links: hover orange
→ ANIMATION: H2 fade-up, button scale-in 0.1s delay
→ convert: [section.final-cta.dark + footer]

---

## MOBILE FLOATING BOTTOM NAV
> notes: Appears after user scrolls past hero. Sticky bottom. 3 actions.

```
MOBILE ONLY:
┌──────────────────────────────────────────────┐
│ [BTN-WA: "WhatsApp"]  [Pakej ↑]  [Daftar →] │
└──────────────────────────────────────────────┘
```

→ Position: fixed bottom 0, width 100%, z-index 999
→ bg: white, border-top 1px solid #E5E5E5, box-shadow 0 -2px 12px rgba(0,0,0,0.1)
→ 3 buttons: equal 1/3 width each, padding 14px 0
→ WA button: green (#16A34A) bg, white text
→ Pakej: outline orange, navy text
→ Daftar: solid orange, white text
→ HIDE on desktop (display:none above 768px)
→ SHOW after 400px scroll (IntersectionObserver or scroll event)
→ convert: div.mobile-floatnav.fixed

---

# PLACEHOLDER CHECKLIST — MUST RESOLVE BEFORE HTML BUILD

| Placeholder | Owner | Status |
|---|---|---|
| `[IMG_HERO_AFIFUDEEN]` | Afifudeen | ⬜ Pending |
| `[IMG_PKG_BASIC_THUMB]` | Designer | ⬜ Pending |
| `[IMG_PKG_PREMIUM_THUMB]` | Designer | ⬜ Pending |
| `[IMG_PKG_ELITE_THUMB]` | Designer | ⬜ Pending |
| `[IMG_TESTIMONIAL_WA_1]` | Afifudeen | ⬜ Pending |
| `[IMG_TESTIMONIAL_WA_2]` | Afifudeen | ⬜ Pending |
| `[IMG_GUARANTEE_BADGE]` | Designer | ⬜ Pending |
| `[IMG_THREADS_SCREENSHOT]` | Afifudeen | ⬜ Pending |
| `[VIDEO_PREVIEW]` | Afifudeen | ⬜ Pending |
| `[MODUL_BASIC_LIST]` | Afifudeen | ⬜ Pending |
| `[MODUL_PREMIUM_LIST]` | Afifudeen | ⬜ Pending |
| `[MODUL_ELITE_LIST]` | Afifudeen | ⬜ Pending |
| `[SLOT_COUNT]` | Afifudeen | ⬜ Pending |
| `[NO_WHATSAPP]` | Afifudeen | ⬜ Pending |
