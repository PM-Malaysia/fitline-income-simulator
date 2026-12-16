# How to edit the Income Simulator (index.html)

Live site: https://pm-malaysia.github.io/fitline-income-simulator/
Repository: https://github.com/PM-Malaysia/fitline-income-simulator
Line numbers below are for **v1.25**. They can shift after any edit, so always find a line with **Ctrl+F** (Cmd+F on Mac) using the "Search for" text.

## How to make a change
1. Open the repository, click **index.html**, then the **✏️ pencil** icon.
2. Press **Ctrl+F** and type the "Search for" text from the table below.
3. Change **only the number or the words inside the quotes**.
4. Click **Commit changes** (top right), type a short note such as "Onboarding bonus €120", then **Commit changes** again.
5. Wait 1–2 minutes, open the live site and press **Ctrl+Shift+R** to reload. Check that your change shows.

## Safety rules
- Never delete or add quote marks `'` `"`, commas `,`, colons `:` or brackets `{ } [ ]`. One missing character can stop the whole page from loading.
- Numbers use a dot for decimals and no commas: `5676.25`, not `5,676.25`.
- Change one thing at a time, then check the live site before the next change.
- **If the site breaks:** open index.html → **History** → open the last good version → copy its full content → edit index.html → paste over everything → Commit. This puts the site back the way it was.
- After you change something yourself, tell Claude, so the skills and prompts stay in step with the live code.

## Where things are

### Prices and points

| To change | Search for | Line (v1.25) | Example |
|---|---|---|---|
| 3-month autoship points / retail price | `as3: {` | 465 | `pts: 106, rp: 822.50` |
| 6-month autoship points / retail price | `as6: {` | 466 | `pts: 106, rp: 822.50` |
| Quick Start Set points / retail / member price | `qs:  {` | 467 | `pts: 500, rp: 5676.25, memberPrice: 3488.00` |
| Any product (name, points, price) | the product name, e.g. `FitLine Whey` | 767–842 | `pts: 22, rp: 320` |
| AI Scanner Starter Set | `AI Scanner` | 842 | `pts: 450, rp: 3310, memberPrice: 2648` |

**To add a new product,** copy an existing product line inside the product list (search `var CATALOGUE`), paste it as a new line just below, and change the code, name, points and price. Keep the comma at the end of the line, except on the very last line of the list.

**Card text on the Step 1 package cards** (for example "106 P / month", "500 P"): search `var sub = k === 'tp'`.

### Bonuses

| To change | Search for | Line (v1.25) | Also change |
|---|---|---|---|
| Onboarding Training Bonus (€ per Quick Start Set) | `var ONBOARDING_EUR` | 476 | Line 710: search `Quick Start Set (€100` and change the € text |
| Direct Sponsor Bonus (€ per 6-month autoship) | `SPONSOR_AS6_EUR = 25` | 476 | Line 709: search `6-month autoship (€25` and change the € text |
| Point value / exchange rate | `var POINT_EUR` | 436 | Many on-screen texts say "0.51" and "4.60". Ask Claude to change these. |
| Top Management Bonus % by rank | `var TMB_PCT` | 461 | — |
| 4-leg TMB bonus (+0.5%) | `var TMB_LEG_BONUS` | 455 | — |
| Royalty % per level | `var ROY = ` | 462 | `{ p: 5, min: 'M' }` = 5%, from Manager |
| Car Bonus amounts (€) | `var CAR = ` | 473 | `IMM: [130, 180, 'M', 3, 5]` = tier 1 €130 at 3 legs, tier 2 €180 at 5 legs |
| Pension Plan totals (€) | `var PENSION` | 474 | — |
| Fast Achievement Bonus (€) | `var FAB = ` | 475 | — |
| Top Retailer Bonus thresholds | `me.pts >= 5000` | 702 | `5000 ? 5` = 5% at 5,000 P; `2500 ? 3` = 3% at 2,500 P |
| Products that count points only | `var POINTS_ONLY` | 470 | — |
| Products with no Personal Rebate | `var NO_REBATE` | 471 | — |

### Ranks

| To change | Search for | Line (v1.25) |
|---|---|---|
| Rank names | `var RANK_NAMES` | 439 |
| Rank qualifications (volume and legs) | `var LADDER` | 441 |
| Rank colours | `var RANK_COLORS` | 760 |

### Wording

| To change | Search for | Line (v1.25) |
|---|---|---|
| Version badge (top bar) | `id="versionBadge"` | 300 |
| Disclaimer under the tree | `id="disclaimer"` | 370 |
| Welcome question | `Welcome to the FitLine` | 417 |
| Tour steps (titles and text) | `var TOUR = ` | 1313 |
| Manager options (Next qualification) | `1. 600 Personal` | 600 |

## When to ask Claude instead
Ask Claude for anything that changes **how** something is calculated (a new rule, a new bonus, a new condition), changes the layout, or touches many lines. Claude also runs the tests, including the 5 × 5 figures, before sending a new index.html.
