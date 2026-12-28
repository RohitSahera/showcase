<p align="center">
  <img src="assets/banner.png" alt="Rohit Sahera — Project Showcase" width="100%" />
</p>

# Project Showcase

Selected personal tools, interactive machine learning explainers, and editorial systems built by **Rohit Sahera**.

[rohitsahera.com](https://rohitsahera.com/) · [GitHub Profile](https://github.com/RohitSahera) · [Instagram](https://www.instagram.com/rohit_sahera/)

---

## Contents

- [My Library](#my-library)
- [Home Helper](#home-helper)
- [Study Clock](#study-clock)
- [Fun Clock](#fun-clock)
- [Gradient Descent Visual Guide](#gradient-descent-visual-guide)
- [AI, This Week](#ai-this-week)

---

## My Library

A personal digital library and reading workspace running at the edge on **Cloudflare Workers & R2**.

![My Library interface preview](assets/my-library.jpg)

**Highlights**
- Stores books, covers, and thumbnails in R2 with cached catalog listings for fast navigation.
- Tracks reading progress and lets titles be tucked away cleanly without deleting them.
- Built-in companions beyond reading: `/journal`, `/stats`, and `/type/*` typing practice routes.
- Integrated local **Kokoro TTS** worker (`/_assets/kokoro-worker.js`) for hands-free listening.

**Stack:** Cloudflare Workers · R2 · JavaScript · Kokoro TTS

---

## Home Helper

A full-stack property, tenant, and rental operations tool backed by **Cloudflare Workers, D1 (SQLite), and R2**.

![Home Helper architecture and interface preview](assets/home-helper.svg)

**Highlights**
- Models `rooms`, `tenants`, `meter_readings`, `rent_charges`, `electricity_charges`, `payments`, `payment_allocations`, and `ledger_entries` in a migrated D1 schema.
- Stores all currency in **integer paise** to eliminate floating-point rounding drift.
- Automates electricity billing from previous/current meter deltas and per-unit rates, with unique period constraints on monthly rent.
- Includes an R2-backed tenant document vault (with expiry dates), salted password auth (`owner_auth`), and full `audit_logs`.

**Stack:** Cloudflare Workers · D1 (SQLite) · R2 · JavaScript

---

## Study Clock

A calm, distraction-free personal study stopwatch, task time tracker, and weekly focus insights workspace.

![Study Clock interface preview](assets/study-clock.jpg)

**Highlights**
- Built for deep focus sessions without gamified clutter.
- Pairs a live stopwatch with session tasks and daily/weekly focus breakdowns.
- Backed by Cloudflare Workers & R2 storage, with automated Node.js tests (`node --test tests/*.test.js`).

**Stack:** Cloudflare Workers · R2 · ES Modules · Node Test Runner

---

## Fun Clock

A companion stopwatch and reflection space built around intentional leisure, media tracking, and healthier daily habits — using the same lightweight edge architecture as Study Clock.

**Stack:** Cloudflare Workers · R2 · ES Modules · Node Test Runner

---

## Gradient Descent Visual Guide

An interactive machine learning lab embedded directly inside an article on [rohitsahera.com](https://rohitsahera.com/) (*"Gradient descent: finding the way down"*).

![Gradient Descent Visual Guide preview](assets/gradient-descent.jpg)

**Highlights**
- Teaches gradient descent using one consistent five-point linear regression example (`[gradient_descent_guide]` shortcode, v1.3.1).
- Performs real batch-gradient updates to both **slope (`m`)** and **intercept (`b`)** and recomputes loss live from the underlying data.
- Turns abstract partial derivatives into something you can step through and watch converge.

**Stack:** WordPress Plugin (PHP) · JavaScript · Data Visualization

---

## AI, This Week

A custom digital broadsheet system powering weekly curated AI news editions on [rohitsahera.com](https://rohitsahera.com/).

![AI, This Week broadsheet preview](assets/ai-this-week.jpg)

**Highlights**
- Scoped assets that load only on the edition post (`has_shortcode`), keeping the rest of the site lightweight.
- Editorial typography built with **Libre Baskerville** and **DM Sans** on warm archival paper tones.
- Designed to present weekly AI, ML, and data science signal clearly without feed clutter.

**Stack:** WordPress Plugin (PHP 8.2+) · Editorial CSS · Typography

---

<sub>Visuals above are clean interface & concept previews representing each project's layout and architecture. More writing and build notes at <a href="https://rohitsahera.com/">rohitsahera.com</a>.</sub>
