# Glaral — Small tools. Big possibilities.

An independent product studio shipping free, useful tools, apps and games — live at **https://glaral-v1.vercel.app**.

No accounts. No subscription on the free tier. Everything here is original code, released under the [MIT License](LICENSE).

## The studio

- **Prompt Studio** — build a clear, structured prompt for your preferred AI assistant. Runs entirely in your browser.
- **Udhar** — a simple personal ledger for money you lend and receive. Per-person balances, dated history, JSON backup and restore.
- **SplitVideo** — split, crop and resize videos in the browser. Turn longer footage into formats that fit where you post. No upload.
- **NCR Drive** — a Delhi-NCR driving game, in active development.
- **Cosmic Drop** — a physics merge puzzle. Coming soon.

The studio is a Next.js app in [`studio/`](studio/) (Vercel + Supabase). See [`studio/README.md`](studio/README.md) to run it.

## The Hindu calendar

The original Glaral app is still in this repo (root: `index.html`, `panchang.js`, `festivals.js`), live at **https://glaral.com** — a precise, on-device Hindu panchang for anywhere on Earth.

- **Today view (free):** tithi, paksha, nakshatra, yoga, karana, vara, sunrise/sunset/moonrise, Rahu Kaal, Yamaganda, Gulika, Abhijit — for 150+ world cities or your GPS location.
- **Monthly calendar (Pro):** any month, daily tithis with festival markers.
- **Festival list (Pro):** all major festivals for the year, computed for your city.
- Amanta / Purnimanta month toggle. PWA — installable, works offline.

One-time **$6.99** Pro via Dodo Payments. No subscription. `config.js` holds the payment link; `api/webhook.js` issues license keys on `payment.succeeded`; `api/verify.js` verifies them. See [DEPLOY.md](DEPLOY.md).

### The engine

`panchang.js` + `festivals.js` are an **original implementation** (no copied code):

- Meeus low-precision solar theory + nutation, 25-term lunar theory (Meeus Table 47.A)
- Lahiri ayanamsa, transit-based sunrise/sunset, moonrise scan
- Rule-based festival nirnaya (pradosh-vyapini, udaya-tithi, Bhadra rules, kshaya-tithi fallbacks, solar-month gating for Onam)

**Validated: 45/45 against Drik Panchang** (23 dates for 2026 + 22 for 2025), including tricky cases: Holika Dahan Bhadra shift, Diwali pradosh-vyapini, kshaya-tithi Ugadi/Vasant Panchami, Karva Chauth, Chhath keep-first-day. Run: `node validate.cjs`.

## License

MIT — see [LICENSE](LICENSE).
