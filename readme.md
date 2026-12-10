# ONYX Cross County — Black Car Service

Official static landing page, interactive rate estimator, and printable invoice generator for **ONYX Cross County Black Car Service** (St. Louis Metro & Cross County, Missouri).

## Overview

`index.html` is a self-contained, zero-dependency static web page designed for instant deployment on **Cloudflare Pages** or **GitHub Pages**.

- **Brand & Aesthetic:** Dark obsidian and champagne gold theme (`Cormorant Garamond` + `Inter`), responsive layout, and mobile navigation drawer.
- **Fleet Showcase:** Quick-select vehicle cards that pre-fill the booking estimator.
- **Protection Tiers:** Status (chauffeur, included in base rate), Shield (quoted on request), and Perimeter (quoted on request).
- **Live Booking & Invoice Builder:** Calculates `Hours × Rate × Qty` with a 3-hour minimum, optional gratuity presets or custom dollar amount, inline validation, and an in-page printable PDF invoice (`window.print()`) with one-click summary copy and pre-filled dispatch email.

## Rate Card (Status / Chauffeur)

| Vehicle | Hourly Rate | Minimum | 3-Hr Base | Notes |
| --- | ---: | --- | ---: | --- |
| 2020 Escalade Sport (Armored HO V8) | $175/hr | 3 hours | $525 | Black/black, black 22s, light-caliber rated |
| 2025 Escalade ESV | $185/hr | 3 hours | $555 | Black on black, extended wheelbase |
| Black Sprinter VIP Conversion | $275/hr | 3 hours | $825 | Executive VIP conversion |

**Terms:** 3-hour minimum. Rates apply to Status (chauffeur) service. Shield and Perimeter protection are quoted separately. Gratuity is at client discretion and not included unless noted. Payment due upon receipt unless other terms are agreed in writing.

**Accepted Payments:** Cash · Card · Zelle · Cash App · Bank Transfer · Stripe

## Repository Structure

```text
ONYX.BLACK-CAR-SERVICE/
├── index.html   # Complete self-contained site, booking calculator, and printable invoice
└── README.md    # Project overview and deployment instructions
```

## Deployment (Cloudflare Pages)

1. Push or upload `index.html` and `README.md` to the `main` branch of `stevenjgeorge87-art/ONYX.BLACK-CAR-SERVICE`.
2. In the Cloudflare Dashboard, go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select `stevenjgeorge87-art/ONYX.BLACK-CAR-SERVICE`.
4. Use these build settings:
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(leave blank)*
   - **Build output directory:** *(leave blank or `/`)*
5. Click **Save and Deploy**. Every commit to `main` automatically redeploys the live site.

## Local Preview

No build step or package manager is required. Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Dispatch & Contact

- **Contacts:** Steve G · Kulture · Dace
- **Phone:** (557) 250-2826
- **Email:** black_boxed@outlook.com
- **Service Area:** St. Louis Metro · Cross County, Missouri
