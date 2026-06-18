# HTML Fix Instructions — sales-page.html
## Pass to: Hermes
## Date: 18 Jun 2026
## Reference files: sales-page-copywriting-v7.md, sales-page-wireframe-v2.md

---

## FIX 1 — Tambah Montserrat font (CRITICAL)

**File:** `sales-page.html`
**Line:** 11 (dalam `<style>`)

Tambah import ini sebagai baris pertama dalam `<style>` tag:

```css
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap');
```

Tukar CSS body font-family:

```css
/* SEKARANG */
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;...}

/* TUKAR KE */
body{font-family:'Montserrat',sans-serif;...}
```

---

## FIX 2 — Featured package kena Elite, bukan Premium (CRITICAL)

**File:** `sales-page.html`
**Line:** 167-169 (`.packages-grid` div)

Sekarang Premium ada class `featured` dan badge "PALING POPULAR". Ini salah. Elite (RM399) kena jadi featured.

**Tukar susunan cards kepada: Basic | Elite | Premium**

Buang `featured` dari Premium card. Tambah `featured` pada Elite card.

```html
<!-- SUSUNAN BETUL -->
<!-- Card 1: Basic -->
<div class="pkg-card">
  <div class="pkg-badge">Basic</div>
  <div class="pkg-name">Asas Data Analytics</div>
  <div class="pkg-price">RM19</div>
  ...
</div>

<!-- Card 2: Elite — FEATURED (tengah) -->
<div class="pkg-card featured">
  <div class="pkg-badge">Elite ⭐</div>
  <div class="pkg-name">Excel Elite Community</div>
  <div class="pkg-price">RM399</div>
  ...
</div>

<!-- Card 3: Premium -->
<div class="pkg-card">
  <div class="pkg-badge">Premium</div>
  <div class="pkg-name">Self-Learning Platform</div>
  <div class="pkg-price">RM97</div>
  ...
</div>
```

CSS `.pkg-card.featured::before` content tukar:
```css
/* SEKARANG */
content:"PALING POPULAR";

/* TUKAR KE */
content:"PALING LENGKAP";
```

Mobile: Elite card kekal `order:-1` supaya dia muncul paling atas dalam mobile view.

---

## FIX 3 — Tambah hero credibility line (CRITICAL)

**File:** `sales-page.html`
**Line:** 116 (dalam `.hero`)

Selepas `<p style="font-size:16px">Bukan sebab susah...</p>`, tambah paragraph ini:

```html
<p style="font-size:16px;margin-bottom:32px"><strong>Afifudeen</strong>, pengajar Excel dengan 119K+ followers di Threads. Dari sifar hingga Anda menjadi orang yang bos, pelanggan, dan penemuduga cari.</p>
```

Pastikan ia muncul SEBELUM `.hero-ctas` div.

---

## FIX 4 — Typo dalam Final CTA button (CRITICAL)

**File:** `sales-page.html`
**Line:** 228

```html
<!-- SEKARANG (typo) -->
Pilih Pakej and Mula Hari Ini

<!-- TUKAR KE -->
Pilih Pakej &amp; Mula Hari Ini
```

Juga tukar warna button. Pada dark background, spec wireframe: white bg, orange text.

```html
<!-- SEKARANG -->
style="background:#fff;color:#1A1C1E"

<!-- TUKAR KE -->
style="background:#fff;color:#C2410C"
```

---

## FIX 5 — Betulkan Title Case dalam copy (MEDIUM)

**File:** `sales-page.html`

Cari dan tukar semua ni (exact string replace):

| Cari | Tukar kepada |
|---|---|
| `Ini Yang Berlaku Bila Skill Tidak Dinaiktaraf` | `Ini yang berlaku bila skill tidak dinaiktaraf` |
| `Afifudeen Sendiri Yang Bimbing` | `Afifudeen sendiri yang bimbing` |
| `Belajar Dalam Komuniti` | `Belajar dalam komuniti` |
| `Akses Seumur Hidup` | `Akses seumur hidup` |
| `Profesional Yang Handle Data Besar` | `Profesional yang handle data besar` |
| `Kami Yakin. Anda Patut Yakin Juga.` | `Kami yakin. Anda patut yakin juga.` |

---

## FIX 6 — Tambah ayat urgency yang missing (MEDIUM)

**File:** `sales-page.html`
**Line:** 181

```html
<!-- SEKARANG -->
<p ...>INTAKE JULAI 2026. 20 SLOT ELITE SAHAJA. Bila penuh, pendaftaran ditutup.</p>

<!-- TUKAR KE -->
<p ...>INTAKE JULAI 2026. 20 SLOT ELITE SAHAJA. Bila penuh, pendaftaran ditutup. Harga semasa tidak dijamin kekal.</p>
```

---

## FIX 7 — Betulkan broken `#preview` anchor (MEDIUM)

**File:** `sales-page.html`
**Line:** 119

Hero button "Tengok Preview Dulu" links ke `#preview` yang tak wujud. Dua pilihan:

**Pilihan A** (kalau video belum ready): Tukar href ke `#pakej` buat sementara.
```html
<a href="#pakej" class="btn btn-outline btn-large">Tengok Preview Dulu</a>
```

**Pilihan B** (recommended): Tambah placeholder video section selepas hero section:
```html
<section id="preview" style="padding:64px 0;background:#1A1C1E;text-align:center">
  <div class="container">
    <h2 style="color:#fff;margin-bottom:8px">Tengok Sendiri. 5 Jam ke 5 Minit.</h2>
    <p style="color:rgba(255,255,255,.6);margin-bottom:28px">Demo sebenar oleh Afifudeen. Video akan dimuatkan tidak lama lagi.</p>
    <div style="background:#2C2F33;border-radius:8px;aspect-ratio:16/9;max-width:640px;margin:0 auto;display:flex;align-items:center;justify-content:center;">
      <span style="color:rgba(255,255,255,.3);font-size:16px;font-weight:600">[ VIDEO PREVIEW — COMING SOON ]</span>
    </div>
    <a href="#pakej" class="btn" style="margin-top:28px;background:#fff;color:#C2410C">Mula Selepas Tonton</a>
  </div>
</section>
```

---

## FIX 8 — Tambah dedicated urgency section (LOW-MEDIUM)

**File:** `sales-page.html`

Tambah section baru sebelum guarantee section (`section.section-orange-tint`):

```html
<section style="background:#1A1C1E;color:#fff;text-align:center;padding:64px 0">
  <div class="container">
    <p style="font-size:12px;font-weight:700;text-transform:uppercase;letter-spacing:.12em;color:#C2410C;margin-bottom:12px">INTAKE JULAI 2026</p>
    <h2 style="color:#fff;margin-bottom:16px">20 Slot Elite Sahaja.<br>Tutup Bila Penuh.</h2>
    <p style="color:rgba(255,255,255,.6);margin-bottom:28px">Harga semasa tidak dijamin kekal.</p>
    <div style="display:inline-block;background:#2C2F33;border:1px solid #C2410C;border-radius:6px;padding:16px 32px;margin-bottom:28px">
      <span style="font-size:28px;font-weight:800;color:#DC2626">[ XX ]</span>
      <span style="font-size:16px;color:rgba(255,255,255,.7);margin-left:8px">slot masih ada</span>
    </div>
    <br>
    <a href="#pakej" class="btn" style="background:#fff;color:#C2410C">Daftar Sekarang, Sebelum Penuh</a>
  </div>
</section>
```

**Note:** `[ XX ]` dalam slot counter tu kena update manually setiap kali slot berkurang.

---

## FIX 9 — Mobile float nav tambah WhatsApp button (LOW)

**File:** `sales-page.html`
**Line:** 235-238

```html
<!-- SEKARANG -->
<div class="mobile-float">
  <a href="#pakej" class="btn btn-outline">Pilih Pakej</a>
  <a href="#" class="btn btn-primary">Hubungi Kami</a>
</div>

<!-- TUKAR KE -->
<div class="mobile-float">
  <a href="https://wa.me/[NO_WHATSAPP]" class="btn" style="background:#16A34A;color:#fff;flex:1;min-width:0;padding:12px 8px;font-size:12px;min-height:44px">WhatsApp</a>
  <a href="#pakej" class="btn btn-outline" style="flex:1;min-width:0;padding:12px 8px;font-size:12px;min-height:44px">Pakej</a>
  <a href="#pakej" class="btn btn-primary" style="flex:1;min-width:0;padding:12px 8px;font-size:12px;min-height:44px">Daftar</a>
</div>
```

**Note:** Tukar `[NO_WHATSAPP]` dengan nombor sebenar format `601XXXXXXXX`.

---

## FIX 10 — Clarify index.html vs sales-page.html (LOW)

Ada dua HTML files dalam folder: `index.html` dan `sales-page.html`.

Untuk deploy ke Cloudflare Pages, `index.html` adalah file default yang akan diload. Confirm dengan Afifudeen:
- Kalau nak pakai `sales-page.html` sebagai homepage, rename ke `index.html` (atau delete `index.html` lama dan rename).
- Atau biarkan `index.html` sebagai redirect/landing yang point ke `sales-page.html`.

---

## PLACEHOLDERS YANG MASIH PENDING (bukan dalam scope HTML fix)

Benda-benda ni kena Afifudeen provide dulu sebelum boleh implement:

| Placeholder | Kena dari siapa |
|---|---|
| `[NO_WHATSAPP]` nombor WA sebenar | Afifudeen |
| Video preview 60 saat | Afifudeen |
| Module content setiap pakej (Basic/Premium/Elite) | Afifudeen |
| Gambar/photo Afifudeen untuk hero | Afifudeen |
| WA screenshot testimoni (2 keping) | Afifudeen |
| Slot count semasa untuk urgency counter | Afifudeen |
