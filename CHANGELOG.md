# Every Drop · Changelog

Live app: https://vortexxs.github.io/every-drop/
Git tags: `v1` (before the user-testing changes), `v2`, `v2.1`, and `v2.2` (this release).

## v2.2 · 19/12/2026 · tanker ordering, partner equipment, sensor labels

| Change | Why |
|---|---|
| Tanker page: the person picks their area on the page and types how many litres they need. The app shows the preferential price for that area (litres × the area's rate, rounded up to a quarter dinar) and the area's partner tanker (demo name, non-dialable demo number, hours, Request). Rates: near 1.30, mid 1.50, far 1.70 JOD/m³ by distance to the well, assumption **A17**; compared with the usual 1.80 JOD/m³ (**A18**, the prototype's 9 JOD per 5,000 L). | The person does not set the price: we agree a preferential price with each area's suppliers and offer it as a service. |
| Removed "Tanker water price" (price typed by the person) and "Your tanker contacts". The "do you need a tanker?" estimate now uses the area's rate. | Same reason: the price comes from the partner agreement. |
| Tanks, pumps and sensors page: no list of supplier prices. Tank from our partners → Smart package; pump from our partners → Premium; sensor we import and recommend → Lite. Each shows only the package price (cash or instalments) and a link to the package. | Equipment is sold only inside the packages, from our partners. |
| Home: "Water lasts", "Daily allowance" and "Next supply" carry "From the sensor". "Essential needs" and flexible water keep "Based on your data" (they come from the number of people). | The level-based numbers come from the sensor reading. In this demo the sensor is simulated, and the badge says so. |
| Assumption labels A1–A5 renamed A18–A22 (tanker prices, tank prices, pump prices, sensor price, arrival times); A17 added. Migration `20261219090000_v2_2_partner_tanker_rate_and_relabel.sql`. The label test now fails on any A1–A7. | The business model register uses A1–A14 for other things. |

## v2.1 · 18/12/2026 · relabel only, no behaviour change

| Change | Why |
|---|---|
| Assumption labels renamed: A7 (2026 water tariff) → **A15**; A6 (water per activity) → **A16**. This covers the bill card ("Expected bill · water only · 2026 tariff (A15)" and the chip next to "Water bill this month"), the chips on every activity in Today's plan, the Plan subtitle in English and Arabic, `app/assets/tariff.json`, and the assumptions list in the database (migration `20261218150000_v2_1_relabel_a6_a7.sql`). | The business model register already uses A1–A14, where A6 = sales volume and A7 = 20% pay cash. One label must not mean two things. |
| New test in `app/test/screens_agree_test.dart` fails if "A6" or "A7" appears on the rendered bill card, Home or Plan. | So the old labels cannot come back. |

The v2 notes below keep the old names A6/A7 as they were at the time.

## v2 · 18/12/2026 · after user testing

### Final fixes before submission (this round)

| Change | Why |
|---|---|
| The daily allowance always equals the sum shown under it: usable water in the daily zone ÷ days to the next pumping (2,000 ÷ 7 = 286 L/day). | Under high use, Home showed "0 L/day" while the line under it said "2,000 L ÷ 7 days to pumping", so the number and its sum disagreed. |
| When use is higher than the allowance, the allowance stays the same and a separate red line says: "You're using about 760 L/day, above your 286 L/day allowance". | Higher use is a warning about behaviour, not a change to how much water is allowed. |
| Flexible water = allowance − (needs + any leak). The shortfall bar on Home and "Save … L a day" in Alerts use this. | Higher use and leaks still show up as a shortfall, while the allowance figure stays true. |
| The leak no longer appears inside the allowance formula on Home. | The allowance does not subtract the leak any more, so the formula would have been wrong. |
| New test `app/test/screens_agree_test.dart` renders Home and Alerts with the same data and checks that days left, allowance, savings and flexible litres match (3 cases: short, enough, high use). | Alerts showed "5.9 days" while Home showed "7.1". Both screens already read the one `forecast()`; the gap came from screenshots taken with different data. The test now guards it. |
| Packages page header: "This version runs on a simulated sensor. With a package, a real sensor reads the level and alerts you." | The old text ("This version uses manual readings") was no longer true after the simulated sensor was added. |
| Packages: removed "A sensor subscription per tank" and "App subscription: monitoring, leak alerts and tips". Each package keeps cash / 12 / 24 months with totals, "Includes installation, the app and maintenance", "App plan: 3 JOD a month, a separate line" and "Suggested price". | The removed lines contradicted the new pricing, where the app plan is one separate line. |
| Sensor badge everywhere: "Simulated sensor · demo" / «حساس محاكاة · للعرض». | Nobody should mistake demo readings for a real sensor. |
| The expected water bill card moved up on Home, right under the number cards, labelled "Expected bill · water only · 2026 tariff (A7)". | It was at the bottom of Home and easy to miss. The label now names the assumption. |

### Earlier in v2 (deployed 17–18/12/2026)

| Change | Why |
|---|---|
| The app opens on household setup, not sign-in. Sign-in moved under More. | Sign-in came before anything useful. |
| 70 L per person is labelled a starting value you can change. | It is an assumption, not a fact about the household. |
| Every number on Home has a line explaining its sum. "Based on your data" replaces "estimate" on numbers from setup; other figures carry an assumption label (A1–A7). | Numbers were not explained, and the team rule is that every number has a source or an assumption label. |
| The hidden "margin day" was removed from the allowance. The margin is shown on its own line. | It made "lasts", "allowed" and "needed" disagree. |
| One high-use day asks "Did you use more today?" (Yes / No, check for a leak). A leak is suspected only after two high days in a row with no emergency marked, or from the night test. An "I used more today (emergency)" button keeps such days out of the leak rule. | One high day could be reported as a leak. |
| Plan: flexible water uses the same figure as Home. Activity amounts carry the A6 label. | Plan and Home showed different numbers. |
| Packages with suggested prices: Lite 48 JOD or 4 × 12; Smart 144 JOD or 12 × 12 or 6 × 24; Premium 288 JOD or 24 × 12 or 12 × 24. Same total in cash or instalments, no interest. The app plan is 3 JOD a month on its own. The request form stores the chosen option. | The packages had no prices. |
| Simulated sensor: readings every 5 minutes with a daily use profile, refills on supply day, leak simulation, and speed controls for demos. Manual entry became "Correct the reading". `docs/SENSOR_API.md` documents the real sensor interface. | So the demo works without hardware, and a real sensor can replace the simulation later. |
| Expected water bill from the 2026 tiered residential tariff (`app/assets/tariff.json`, assumption A7), the extra cost of a leak, and a tanker vs network price comparison. | It turns litres into money people understand. |
| Privacy text says what is kept and why: readings stay on the phone; email only with an account; name and number only when requesting a package. | Clear, honest privacy. |

All numbers that are not from the user's own setup carry an assumption label. No real supplier phone numbers are used; demo data is marked "(Demo)".
