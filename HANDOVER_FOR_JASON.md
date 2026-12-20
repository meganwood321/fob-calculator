# Jason's Calculator — Handover Guide (for Jason's Claude)

**Audience:** Jason's Claude (Claude Code) on Jason's own computer and accounts.
**Purpose:** Explain exactly how "Jason's Calculator" is built and why, so you can recreate it and own it from here.
**Source of truth:** this document, plus the file `CurrencyConverter.html` that should arrive attached to the same email. If the two ever disagree, **the HTML file wins** (it is the live, working app). Use this document to understand the *intent and logic*; use the HTML for exact CSS/markup.

Snapshot date: 2026-12-20. App state: "Phase 7", `DEFAULTS_VERSION = 6`.

---

## 1. What the app is

A single-page **FOB cost calculator** for importing Japanese vehicles into New Zealand. It converts both ways between Japanese Yen and NZD, applying:

- an agent fee (tiered, based on car cost),
- optional extra Japan-side costs,
- a live JPY/NZD exchange rate with a configurable adjustment and a fixed customer margin,
- NZ GST (15%) applied only to the yen-converted portion,
- a set of NZ-side fixed costs (brokerage, freight, compliance, etc.), all **GST-exempt**,
- and a **margin calculation** showing how much the business makes on the deal.

It is used by the business owner and team to quote customers, and by Jason to see margin.

Key design principles: **no frameworks, no build step, no dependencies** — one HTML file with inline CSS and JS. Dark glassmorphism UI. Mobile-friendly.

---

## 2. Tech stack and file layout

```
Currency Converter/            (project root, a git repo)
├── public/
│   ├── CurrencyConverter.html   ← the entire app (~1,500 lines: HTML + CSS + JS)
│   ├── index.html               ← one-line redirect to CurrencyConverter.html
│   └── $ → ¥.png                ← Apple Touch Icon (iPhone home-screen icon)
├── worker.js                    ← minimal Cloudflare Worker that serves public/
├── wrangler.jsonc               ← Cloudflare Worker config
└── PROJECT_NOTES.md             ← running project notes
```

- **Language:** plain HTML / CSS / JavaScript. No npm, no bundler, no framework.
- **Exchange rate API:** `https://open.er-api.com/v6/latest/NZD` (free, **no API key**). Read `data.rates.JPY` (yen per 1 NZD).
- **Persistence:** browser `localStorage` only (per device/browser). There is no backend and no database.
- **Hosting:** Cloudflare Workers (static assets) with a Cloudflare Access login gate (section 10).

`public/index.html` contents:
```html
<!-- Redirect to the calculator -->
<meta http-equiv="refresh" content="0; url=CurrencyConverter.html">
```

`<head>` essentials in `CurrencyConverter.html`: charset UTF-8, viewport meta, three cache-control meta tags (`no-cache, no-store, must-revalidate`, `Pragma: no-cache`, `Expires: 0`), title "Jason's Calculator", and an `apple-touch-icon` link pointing at the PNG. (See section 9 for why the cache tags exist.)

---

## 3. Rates — the foundation of every calculation

```
midRate        = data.rates.JPY from the API           (e.g. 92.93 yen per NZD)
rateAdjust     = "Spot Buy Rate Adjustment" variable   (default -1.80, editable)
spotBuyRate    = midRate + rateAdjust                  ("Estimated Spot Buy rate")
YEN_MARGIN     = 0.70  (hard-coded constant, NOT editable in the UI)
customerRate   = spotBuyRate - YEN_MARGIN              ("Customer rate")
```

- `rateAdjust` is negative: the business buys yen slightly worse than mid-market, so the estimated rate is *lower* than mid.
- The **0.70 gap** between spot buy and customer rate is the business's yen-conversion profit (see "Rate Markup" in section 6). It is a separate concept from `rateAdjust` — people often confuse the two. If Jason wants the 0.70 to be configurable, add it to the Variables panel; it is a hard-coded `const YEN_MARGIN = 0.70` today.
- Both rates display at the top of the app to 2 decimal places.
- **Fetching:** `fetchRate()` runs on page load, every 30 minutes via `setInterval`, and again on the `visibilitychange` event whenever the page becomes visible (so a phone that was backgrounded refreshes when reopened). The fetch uses `{ cache: 'no-store' }`.
- **Offline fallback:** if the fetch fails and no rate has ever loaded, `liveYenRate = 90.0` and the display shows "(offline)"; the status line says "Could not fetch live rate. Using fallback." The status line otherwise shows "Rate updated: <local datetime>".
- Until the first rate arrives, the rate spans show "..." and calculations produce a customer rate of 0.

---

## 4. Inputs and the two directions

A toggle switch at the top selects direction. **Default on load: Yen → NZD** (toggle unchecked = left side). `directionToggle.checked === false` means Yen→NZD.

Shared inputs:
- **Amount input** (comma-formatted as you type via a `formatWithCommas` helper that preserves the cursor).
- **Agent dropdown:** Nichibo, WEINS, NTP, Autobacs, Gulliver, Heiwa.
- **Additional Japan Costs** field (¥, entered ÷1000). Visible in both directions. When the agent or direction changes it auto-fills with that agent's default (`JAPAN_COSTS`: WEINS = ¥7,500, all others 0). Field is blank when the default is 0.
- **Option toggles:** European?, Statement of Compliance? (only visible when European = on; turning European off hides it and unticks it), Compliance?, Heat Treatment?, EV Loading?
- **Variables panel** (section 7).

> **Yen ÷1000 convention:** yen inputs are typed in thousands — typing `3500` means ¥3,500,000. The code multiplies by 1000 for the car-cost input (only in Yen→NZD mode) and for Additional Japan Costs (`parseJapanCostsValue() * 1000`). The NZD input is *not* scaled. The placeholder text reads `0 (e.g. 3500 = ¥3,500,000)`.
>
> Note on WEINS: `JAPAN_COSTS.WEINS = 7500` yen, so the prefilled field value is `String(7500/1000)` = `"7.5"`, i.e. ¥7,500. Keep that quirk consistent if you change the default.

### 4.1 Yen → NZD (default)

Input = **Car Cost** (yen).

```
carCostYen        = input × 1000
agentFeeYen       = tier lookup on carCostYen           (section 5)
additionalJapan   = japanCostsInput × 1000
FOB (yen)         = carCostYen + agentFeeYen + additionalJapan

nzdExclGST        = FOB / customerRate
gst               = nzdExclGST × 0.15
nzdInclGST        = nzdExclGST + gst
nzdCostToCustomer = nzdInclGST + fixedCosts             (fixedCosts: section 4.3)
```

Result boxes: left = **NZD Cost to Customer** (highlighted/output), right = **FOB (¥)**.

### 4.2 NZD → Yen

Input = **NZD Cost to Customer** (what the client pays).

```
nzdInclGST   = nzdCostToCustomer - fixedCosts
gst          = nzdInclGST × 3/23          (extract 15% GST from a GST-inclusive amount)
nzdExclGST   = nzdInclGST - gst
FOB (yen)    = nzdExclGST × customerRate
```

Then derive **Car Cost** by solving a circular reference (the agent fee depends on car cost, and car cost = FOB − agent fee − Japan costs):

```
carCost = FOB
repeat up to 10 times:
    (fee, margin) = tier lookup on carCost
    newCarCost    = FOB - fee - additionalJapan
    if newCarCost == carCost: stop
    carCost = newCarCost
```

Result boxes: left = **Car Cost (¥)** (reuses the NZD box element with label "Car Cost", sub "in yen", styled red via a `yen` class), right = **FOB (¥)**.

### 4.3 Fixed costs (all GST-exempt)

```
fixedCosts = brokerage + freight + faf + baf + marineInsGst      (always applied)
           + soc            if European AND SoC toggled
           + compEuro       if Compliance toggled and European
           + compOther      if Compliance toggled and not European
           + heat           if Heat Treatment toggled
           + ev             if EV Loading toggled
```
`freight` is **not** in the Variables panel — it is set per agent from `AGENT_FREIGHT` (customer charge) at calculation time.

### 4.4 THE critical GST rule

**Every fixed cost is GST-exempt.** GST applies only to the NZD value that comes from the yen conversion.
- Yen→NZD: compute GST on the yen-converted base first, *then add* the fixed costs on top.
- NZD→Yen: *subtract* the fixed costs first, *then extract* GST (×3/23) from what remains.
Getting this order wrong was a major early bug ("KEY FIX" in the history). Do not "simplify" it.

### 4.5 Rounding / display
All NZD figures display as whole dollars (`Math.round`, thousands separators, `-` sign for negatives, prefix `$`). Yen displays as `¥` + rounded + separators. Calculations keep full precision; only the display is rounded.

---

## 5. Agent fee data

All six agents share **one 28-tier schedule** (`TIERED_FEES`), referenced by every agent in `AGENT_FEES` (so it's defined once). Each tier has `low`, `high` (car cost range in yen, inclusive), `fee` (what the customer is charged, "oncharge") and `margin` (= oncharge − the agent's actual fee; this is the business's profit on the agent fee).

If the car cost is ≤ 0 → fee 0, margin 0. If it is above the top tier, use the top tier.

```js
const TIERED_FEES = [
  { low: 1,        high: 500000,   fee: 88000,  margin: 26000  },
  { low: 500001,   high: 1000000,  fee: 94000,  margin: 29000  },
  { low: 1000001,  high: 1500000,  fee: 114000, margin: 39000  },
  { low: 1500001,  high: 2000000,  fee: 124000, margin: 42000  },
  { low: 2000001,  high: 2500000,  fee: 140000, margin: 53000  },
  { low: 2500001,  high: 3000000,  fee: 155000, margin: 60000  },
  { low: 3000001,  high: 3500000,  fee: 170000, margin: 65000  },
  { low: 3500001,  high: 4000000,  fee: 185000, margin: 70000  },
  { low: 4000001,  high: 4500000,  fee: 215000, margin: 90000  },
  { low: 4500001,  high: 5000000,  fee: 245000, margin: 120000 },
  { low: 5000001,  high: 5500000,  fee: 275000, margin: 150000 },
  { low: 5500001,  high: 6000000,  fee: 305000, margin: 180000 },
  { low: 6000001,  high: 6500000,  fee: 335000, margin: 210000 },
  { low: 6500001,  high: 7000000,  fee: 365000, margin: 240000 },
  { low: 7000001,  high: 7500000,  fee: 395000, margin: 270000 },
  { low: 7500001,  high: 8000000,  fee: 425000, margin: 300000 },
  { low: 8000001,  high: 8500000,  fee: 455000, margin: 330000 },
  { low: 8500001,  high: 9000000,  fee: 485000, margin: 360000 },
  { low: 9000001,  high: 9500000,  fee: 515000, margin: 390000 },
  { low: 9500001,  high: 10000000, fee: 545000, margin: 420000 },
  { low: 10000001, high: 10500000, fee: 585000, margin: 460000 },
  { low: 10500001, high: 11000000, fee: 615000, margin: 490000 },
  { low: 11000001, high: 11500000, fee: 645000, margin: 520000 },
  { low: 11500001, high: 12000000, fee: 675000, margin: 550000 },
  { low: 12000001, high: 12500000, fee: 705000, margin: 580000 },
  { low: 12500001, high: 13000000, fee: 735000, margin: 610000 },
  { low: 13000001, high: 13500000, fee: 765000, margin: 640000 },
  { low: 13500001, high: 14000000, fee: 795000, margin: 670000 }
];
const AGENT_FEES = { Nichibo: TIERED_FEES, WEINS: TIERED_FEES, NTP: TIERED_FEES,
                     Autobacs: TIERED_FEES, Gulliver: TIERED_FEES, Heiwa: TIERED_FEES };
```

Agent selection still matters for **freight** and **default Additional Japan Costs**:

```js
const AGENT_FREIGHT = {            // costToCustomer = charged; costToSBL = actual cost to the business
  Nichibo:  { costToCustomer: 2072, costToSBL: 1570 },
  WEINS:    { costToCustomer: 2262, costToSBL: 1850 },
  NTP:      { costToCustomer: 2262, costToSBL: 1850 },
  Autobacs: { costToCustomer: 2262, costToSBL: 1850 },
  Gulliver: { costToCustomer: 2262, costToSBL: 1850 },
  Heiwa:    { costToCustomer: 2262, costToSBL: 1850 }
};
const JAPAN_COSTS = { Nichibo: 0, WEINS: 7500, NTP: 0, Autobacs: 0, Gulliver: 0, Heiwa: 0 };  // yen
```
("SBL" = Simon Beirne Ltd, the business.) The original source for fee tiers was an Excel spec (`Currency Converter.xlsx`, sheets "Agent Fees" and "Input Table") — ask the owner if you need the spreadsheet to update tiers.

---

## 6. Margin calculation

Displayed in green under the agent row with a "Breakdown" button that toggles a collapsible 3-part panel. **Total margin (NZD) = Part 1 + Part 2 + Part 3.**

**Part 1 — Variable margins** (charge to customer − actual cost to business), summed over applicable items:

| Item | Customer charge (default) | Actual cost | Margin |
|---|---|---|---|
| Brokerage | $575 | $0 | $575 |
| Freight (Nichibo) | $2,072 | $1,570 | $502 |
| Freight (all others) | $2,262 | $1,850 | $412 |
| FAF | $1 | = charge | $0 (pass-through) |
| BAF | $250 | = charge | $0 (pass-through) |
| Marine Insurance GST | $110 | $110 | $0 |
| Statement of Compliance (European + SoC only) | $440 | $390 | $50 |
| Compliance — European | $1,900 | $1,900 | $0 |
| Compliance — Other | $1,100 | $1,100 | $0 |
| Heat Treatment | $225 | $225 | $0 |
| EV Loading | $575 | $575 | $0 |

FAF and BAF are coded as exact pass-throughs (`costs.faf - costs.faf`), so editing their customer charge never creates margin. The others use the `ACTUAL_COSTS` constant (freight uses `AGENT_FREIGHT[...].costToSBL`). If a customer-charge variable is edited, its margin updates live.

**Part 2 — Agent fee margin:**
`agentMarginNZD = agentMarginYen / spotBuyRate` (the tier's `margin` converted at the *spot buy* rate).

**Part 3 — Rate markup** (profit from the 0.70 yen gap on all FOB yen):
`rateMarkup = FOB_yen × 0.70 / (customerRate × spotBuyRate)`

(Intuition: FOB/customerRate is the NZD the customer pays for the yen; FOB/spotBuyRate is what it costs the business; the difference simplifies to the formula above.)

Margin is computed ex-GST concepts only; GST is not included in any margin part.

---

## 7. Variables panel and persistence

A "⚙ Variables" button (top right of header) opens a table of editable values:
Spot Buy Rate Adjustment, Brokerage, FAF, BAF, Marine Insurance GST, EV Loading, Statement of Compliance, Compliance (European), Compliance (Other), Heat Treatment.

**Defaults (current):**
```js
const DEFAULTS_VERSION = 6;
const DEFAULTS = {
  rateAdjust: -1.80, brokerage: 575, faf: 1, baf: 250, marineInsGst: 110,
  soc: 440, compEuro: 1900, compOther: 1100, heat: 225, ev: 575
};
```

**localStorage keys:**
- `fobCalcCosts` — current working values (written on every edit; shows a "Saved" flash for 1.5 s)
- `fobCalcDefaults` — custom defaults set via "Save as New Defaults" (flash: "New defaults saved")
- `fobCalcVersion` — last `DEFAULTS_VERSION` the device saw

**Buttons:** "Reset to Defaults" restores `fobCalcDefaults` if present, else the `DEFAULTS` constant; "Save as New Defaults" stores the current values as the user's own defaults.

**DEFAULTS_VERSION mechanism (important):** on load, if the stored version < `DEFAULTS_VERSION`, the app **deletes both `fobCalcCosts` and `fobCalcDefaults`** and stores the new version. This is how a new default shipped in code reaches every user's device even if they had saved something earlier. **Whenever you change any value in `DEFAULTS`, bump `DEFAULTS_VERSION`** — otherwise existing browsers keep their old saved numbers and look like the change "didn't work". (Side-effect: users' custom defaults are wiped on a bump — warn them.) History: v4 = baseline, v5 = rateAdjust −0.80→−1.80, v6 = BAF $1→$250 (also `ACTUAL_COSTS.baf` changed to 250).

Note: SoC default customer charge is $440 (actual $390). Freight is deliberately *not* editable in the panel.

---

## 8. UI layout (top to bottom) and design

1. Header: "Jason's Calculator" title; right side a button group: **📷 QR** and **⚙ Variables** (both use the `.settings-btn` style; `.header-btns` is a flex row with an 8px gap).
2. Rate info: Estimated Spot Buy rate and Customer rate (numbers in accent blue).
3. Variables panel (collapsed by default).
4. Direction toggle: "Yen to NZD" (left) ⇄ "NZD to Yen" (right).
5. Input field (¥ or $ prefix, label changes with direction: "Input - Car Cost (yen, ÷1000)" / "Input - NZD Cost to Client").
6. Additional Japan Costs input (¥, ÷1000).
7. Two result boxes side by side: left (NZD Cost to Customer, or Car Cost in yen) and right (FOB ¥ with "@ <customerRate>/NZD" sub-line). The output box is highlighted/scaled; the other is dimmed/dashed via `is-output` / `is-input` classes.
8. Agent dropdown row (with the agent fee shown as "Fee: ¥xx,xxx" subtitle when > 0).
9. Margin row: total margin (green) + "Breakdown" toggle → collapsible panel with the 3 parts.
10. Options section ("Options (all GST-exempt)"): European, Statement of Compliance (hidden unless European), Compliance (label shows "$1,900 (European)" or "$1,100 (Other)"), Heat Treatment, EV Loading — iOS-style switches.
11. Auto section ("Additions"/"Deductions (all GST-exempt)" — heading changes with direction): Brokerage, Freight "(agent)", FAF, BAF, Marine Insurance GST — each tagged green "AUTO" (always on).
12. Step-by-step breakdown block (rendered by `brkRow`) showing every line of the calculation in the current direction, with row styles `addition`, `deduction`, `subtotal`, `total`.
13. Status line: rate-updated timestamp or error.
14. QR modal (fixed overlay, white box with a 200×200 QR image, "Scan to open on your phone"; click backdrop to close). The QR image is `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=<APP URL>`. **The app URL is hard-coded in that `<img src>` — change it to Jason's own URL.**

**Design:** dark theme; page background navy gradient `#1a1a2e → #0f3460`; centered glassmorphism card (`backdrop-filter` blur, translucent white background, 460px wide, large radius, soft shadow); accent blue `#5dade2` for NZD values, red `#e74c3c` for yen / car cost, green `#2ecc71` for switches, AUTO tags and margin. Fully responsive; card collapses to the phone width. System font stack. Match this look from the HTML's `<style>` block.

**Initial state on load** (end of script): load costs from localStorage → set direction toggle unchecked and dispatch a `change` event (sets labels/classes) → `fetchRate()` → `setInterval(fetchRate, 30*60*1000)` → `visibilitychange` listener calling `fetchRate()` when visible.

---

## 9. Hard-won lessons (don't re-learn these)

1. **Stale rate on phones:** mobile browsers (and iOS home-screen web apps, which restore from memory instead of reloading) served old cached API responses and old HTML. Fixes that are all in place and all needed: `fetch(..., { cache: 'no-store' })`; the three `Cache-Control/Pragma/Expires` meta tags; and the `visibilitychange` re-fetch. A phone that loaded the app *before* these fixes needs one manual hard refresh.
2. **Defaults not updating** → you forgot to bump `DEFAULTS_VERSION` (section 7).
3. **GST order** (section 4.4).
4. **Variables not updating on mobile:** settings inputs listen to *both* `input` and `change` events and call `saveCosts()` + `calculate()`.
5. **Circular agent fee in NZD→Yen** is solved by the ≤10-iteration loop; do not replace it with a closed form (the tier lookup is a step function).
6. **Currency formatting:** NZD to whole dollars everywhere; fixed spacing/`toLocaleString()` separators.
7. Cloudflare config files: keep `compatibility_date` a few days **in the past** (a build once failed with error 10021 "compatibility date in the future" due to clock skew).

---

## 10. Hosting, deployment and access control

The live app runs as a **Cloudflare Worker serving static assets**, auto-deployed from GitHub, behind **Cloudflare Access (Zero Trust)** so only approved people can open it.

`wrangler.jsonc`:
```jsonc
{
  "name": "jasons-calculator",
  "compatibility_date": "2026-07-01",
  "main": "worker.js",
  "assets": { "directory": "./public", "binding": "ASSETS" }
}
```
`worker.js`:
```js
export default {
  async fetch(request, env) {
    return env.ASSETS.fetch(request);
  }
};
```

**Setting it up on Jason's own accounts** (you'll need: a GitHub account, a free Cloudflare account; Node is NOT needed locally because Cloudflare runs the deploy):

1. **Create the project folder** with the file layout in section 2 and put the attached `CurrencyConverter.html` into `public/`. Add `index.html` (redirect) and the icon PNG if wanted. `git init`, commit.
2. **Create a GitHub repo** (private is fine — the app is served from Cloudflare, not GitHub Pages) and push to `main`.
3. **Cloudflare dashboard → Workers & Pages → Create application → import a Git repository** → select the repo. Project name: e.g. `jasons-calculator`. Build command: none. **Deploy command: `npx wrangler deploy`**. Save and deploy. The Worker URL will be `https://<worker-name>.<jasons-account-subdomain>.workers.dev`. Every push to `main` auto-redeploys (~1 minute). If the dashboard ever shows "disconnected from your Git account", use Settings → Build → Git repository → Manage to reconnect, or deployments will silently stop.
4. **Restrict access:** Cloudflare dashboard → **Zero Trust** (pick the Free plan: $0, up to 50 users) → **Access controls → Applications → Add an application → Self-hosted**. Destination: the Worker's `workers.dev` hostname (use "Switch to custom input" if the domain dropdown doesn't list it). Create an **Allow** policy: *Include → Emails* (list individuals) and/or *Include → Email domain* (e.g. everyone `@company.co.nz`). Login method: the default **one-time PIN by email** (no passwords or accounts to create). Then in the Worker's **Domains** tab confirm both the Production and Preview URLs show **Restricted**.
5. **Session length:** the application's *Additional settings → Application session duration* controls how often people re-enter an email code (max 1 month).
6. **Testing the gate:** your own browser may already hold an Access session and skip the login; test in a **private/incognito window**.
7. **Managing users later:** Zero Trust → Access controls → Applications → (the app) → policy → edit the Emails / Email domain rules. If someone says the code never arrives, first check the exact email they typed is in the allow list (or matches the allowed domain), then check spam/junk (mail comes from Cloudflare Access).
8. **After first deploy**, update the hard-coded URL in the QR `<img>` src (section 8) to the new Worker URL, commit and push.

**Local development:** just open `public/CurrencyConverter.html` in a browser (it only needs internet for the rate API). To publish a copy to the Desktop for convenience, copy that one file.

**Git/commit conventions used:** commit after each meaningful change with a clear message; push to `main`; keep `PROJECT_NOTES.md` updated as the running log.

---

## 11. How to rebuild from scratch (suggested order for you, Claude)

1. Create `public/CurrencyConverter.html` with the structure in section 8 and the dark glass styling. (Easiest: start from the attached HTML; otherwise build the markup, then the JS below.)
2. Define the constants: `TIERED_FEES`, `AGENT_FEES`, `AGENT_FREIGHT`, `JAPAN_COSTS`, `ACTUAL_COSTS`, `DEFAULTS`, `DEFAULTS_VERSION`, `YEN_MARGIN`, storage keys.
3. Implement variables load/save/reset/save-as-defaults with the version-bump wipe.
4. Implement `fetchRate`, the adjusted/customer rate helpers, and the three refresh triggers.
5. Implement `getAgentFee`, `getFixedCostsTotal`/`getFixedCostItems`, then `calculate()` with both directions, the iterative car-cost solver, and the 3-part margin.
6. Wire the direction toggle (labels, input prefix, which box is output), the European→SoC visibility rule, comma-formatting inputs, the Japan-costs auto-fill, the Breakdown/Variables/QR toggles.
7. Add `worker.js`, `wrangler.jsonc`, push to GitHub, connect to Cloudflare, add the Access policy.
8. **Verify with a worked example** (below) in both directions before declaring it done.

### Worked example for verification
Assume midRate = 93.00, rateAdjust = −1.80 ⇒ spotBuy = 91.20, customerRate = 90.50. Agent = Nichibo (freight $2,072, Japan costs ¥0). No options toggled (so fixed costs = brokerage 575 + freight 2072 + FAF 1 + BAF 250 + marine ins 110 = **$3,008**). **Yen→NZD**, car cost ¥3,000,000:
- tier ¥2,500,001–3,000,000 → agent fee ¥155,000 (margin ¥60,000)
- FOB = 3,000,000 + 155,000 = **¥3,155,000**
- nzdExclGST = 3,155,000 / 90.50 = 34,861.88
- GST = 5,229.28 → nzdInclGST = 40,091.16
- **NZD cost to customer ≈ 40,091.16 + 3,008 = $43,099** (displays $43,099)
- Margin: variable = 575 + 502 + 0 + 0 + 0 = $1,077; agent margin = 60,000 / 91.20 = $657.89; rate markup = 3,155,000 × 0.70 / (90.50 × 91.20) = $267.57 → **total ≈ $2,002**
Reverse check: enter NZD $43,099 in **NZD→Yen** → FOB should come back ≈ ¥3,155,000 and Car Cost ≈ ¥3,000,000.

---

## 12. Things the new owner should decide/know

- **Ownership transfer is a rebuild, not a login transfer.** Jason's GitHub, Cloudflare account and Access policy are his own; none of the original owner's accounts, tokens or URLs carry over. Do not ask for or reuse anyone else's credentials.
- All business numbers (fee tiers, freight, brokerage, compliance costs, the 0.70 margin, the −1.80 adjustment) are Jason's business data — review them with him and keep them current. Remember: edit `DEFAULTS` → bump `DEFAULTS_VERSION`; edit freight/actual costs/tiers → those are plain constants (no version bump needed, they aren't stored locally).
- Possible future improvements (not built): make `YEN_MARGIN` editable in Variables; make freight editable; store settings server-side so they sync across devices instead of per-browser localStorage; add a worker-side check of the Cloudflare Access JWT (optional hardening — the edge gate already blocks unauthenticated requests).
- Free Cloudflare Zero Trust is limited to 50 users; the exchange-rate API is free with no key but has daily update granularity (mid-rate only refreshes about once a day).
