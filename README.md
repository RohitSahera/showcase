<p align="center">
  <img src="assets/banner.png" alt="Rohit Sahera — Build Index" width="100%" />
</p>

# Selected Builds

A concise index of active public repositories and writing by **Rohit Sahera** — real code, no dead projects, no filler.

[rohitsahera.com](https://rohitsahera.com/) · [GitHub Profile](https://github.com/RohitSahera) · [Instagram](https://www.instagram.com/rohit_sahera/)

---

## 1. [Study Clock](https://github.com/RohitSahera/study-clock) — Open Source

Self-hostable personal study stopwatch, **Focus Lab** analytics workspace, task time tracker, and optional RPG companion built on **Cloudflare Workers & R2**.

- **Verified:** `npm test` runs **10/10 passing automated tests** covering auth, R2 persistence, insights math, CSV import/export, and RPG mechanics.
- **Security:** PBKDF2-SHA256 PIN hashing (100,000 iterations), constant-time comparisons (`timingSafeEqual`), and HMAC-signed `HttpOnly` session cookies.
- **Source & deploy instructions:** [github.com/RohitSahera/study-clock](https://github.com/RohitSahera/study-clock)

---

## 2. [Gradient Descent Visual Guide](https://github.com/RohitSahera/gradient-descent-guide) — Open Source

Interactive WordPress plugin (**v1.4.1**) powering **[Gradient descent: finding the way down](https://rohitsahera.com/gradient-descent/)**.

- Shortcodes: `[gradient_descent_guide]`, `[gd_cover]`, and `[gd_lab]`.
- Uses one consistent five-point linear regression dataset with real batch-gradient updates to slope (`m`) and intercept (`b`) and live loss recomputation.
- Scoped asset loading — scripts and styles enqueue only on posts using the shortcodes.
- **Source & installation:** [github.com/RohitSahera/gradient-descent-guide](https://github.com/RohitSahera/gradient-descent-guide)

---

## 3. [AI, This Week](https://rohitsahera.com/ai-this-week-7-20-dec-2026/) — Editorial Broadsheet

Custom broadsheet publishing format for curated weekly AI, ML, and data science dispatches on [rohitsahera.com](https://rohitsahera.com/).

- [Edition 03 — 7–20 Dec 2026](https://rohitsahera.com/ai-this-week-7-20-dec-2026/)
- [Edition 02 — 30 Nov–6 Dec 2026](https://rohitsahera.com/ai-this-week-30-nov-6-dec-2026/)
- [Edition 01 — 23–29 Nov 2026](https://rohitsahera.com/ai-this-week-23-29-november-2026/)

---

## 4. Private / Personal Builds

- **My Library** — Personal digital library & reader on Cloudflare Workers & R2 (progress sync, journal, stats, typing practice, and local Kokoro TTS narration).
- **Home Helper** — Private personal edge utility. *(Intentionally kept minimal and non-public.)*

---

<sub>Built and maintained by Rohit Sahera · <a href="https://rohitsahera.com/">rohitsahera.com</a></sub>
