# Living-wage craft pricing calculator for artisans

A free, open-source single-page calculator that prices a batch of handmade work
with the maker's own hours counted as a real cost — and then tells the maker, in
plain words, what hourly wage their current price is actually paying them.

Part of **Open MSME**: free tools for micro and small businesses in India and the Philippines. [All tools](https://sreenivas-sadhu-prabhakara.github.io/openmsme/)

Most craft costing counts materials and stops. The hours go in free, the unpaid
hours (sourcing, packing, photographs, answering buyers, keeping accounts) are
never counted at all, and the price ends up near cost. This page is built around
the one number that exposes that:

> revenue at your price − the cash you paid out, divided by your own hours

That figure is the headline. Beside it sits a wage benchmark **you** type in —
a minimum or living wage per day or per month, and the hours in your working
day — and if your
implied rate falls below it, the page says so and shows how much more each piece
has to carry.

## What it computes

- **Your real hourly rate** at the price you charge today, and how it compares
  with your own benchmark (percentage of benchmark, shortfall per hour, shortfall
  per batch).
- **The batch build-up** — materials grossed up by wastage, money paid to
  helpers and job-workers, a share of monthly overhead, and what is left over to
  pay the maker.
- **Per saleable piece** — cash cost, full cost with the maker's time paid, and
  the gap against today's price.
- **Four price bands** — the floor that pays the benchmark wage with no margin,
  wholesale (full cost plus margin), export (wholesale plus an uplift), and
  retail or direct (wholesale plus a markup).

Seconds and breakage reduce the *saleable* piece count rather than the materials,
because the whole batch's cost has to be carried by the pieces that can actually
be sold. Wastage grosses up materials only. Monthly overhead is divided across
the batches made in a month.

## Who it's for

Individual artisans, self-help-group leaders pricing a group's output, and
direct-to-consumer craft founders — in India and the Philippines, in rupees or
pesos.

## The wage reference

The benchmark is **whatever you enter**. No wage amount is built in, because no
single one is right: minimum wages are fixed per State (India) or per region and
sector (Philippines) and change several times a year. Until you type a figure the
page says "No benchmark set", and until you set the hourly wage you intend to pay
yourself it shows no full-cost or fair price (those would value your time at
nothing). The rules below live in one place in the code (`WAGE_REFERENCE` in
`assets/pricing.js`). Checked 29 December 2026.

| Rule | What the page does | In force | Source |
|---|---|---|---|
| **India: Code on Wages, 2019** (sections 5-9) replaced the Minimum Wages Act 1948 and covers **every** employment; each State sets its own rates by area and skill level | Asks for the figure your State has notified for your area and skill level; no "scheduled employment" to look up | from 21 November 2025 (before that only scheduled employments were covered) | https://www.taxmann.com/post/blog/analysis-the-code-on-wages/ |
| **India: wage period** may be daily, weekly, fortnightly or monthly | Lets you enter the figure per day or per month | from 21 November 2025 | same |
| **India: Wages (Central) Rules, 2026** convert monthly = daily x 26, hourly = daily / 8 | Divides a monthly figure by 26 working days (editable: a State may use another number, Arunachal Pradesh uses 30), then by 8 hours (editable) | from 8 May 2026 | https://prsindia.org/billtrack/code-on-wages-central-rules-2026 |
| **Philippines: regional Wage Orders** of the Regional Tripartite Wages and Productivity Boards (DOLE), under RA 6727 | Asks for the daily rate in your region's current order, for your sector and establishment size (for example Metro Manila PHP 755, or PHP 718 for agriculture, retail or service shops with 15 workers or fewer, and manufacturers with fewer than 10; many regions are below PHP 600, and several change between December 2026 and May 2027) | per regional order | DOLE National Wages and Productivity Commission, https://nwpc.dole.gov.ph/ |

The Code on Wages protects employees. A self-employed maker uses the figure only
as a benchmark for their own pay. Earlier versions of this page opened with INR
500 and PHP 600 a day filled in; neither was a current rate for most users, and
both are gone. The page saves nothing, so there is no stored figure to update.

## How to run

It is a static page with no dependencies and no network calls. Serve the folder:

```sh
python3 -m http.server 8137
```

Then open <http://localhost:8137/>. Opening `index.html` straight off disk also
works. Everything is computed in the browser; nothing you type leaves your
device.

## Checking the arithmetic

All the costing rules live in `assets/pricing.js`, a pure module with no DOM and
no network access, so they can be exercised on their own:

```sh
node --test        # or: node tests/pricing.test.js
```

That runs a table of scenarios and edge cases — zero hours, zero quantity, a
batch of one, large batches, fractional quantities, wastage limits, 100% seconds,
overhead with no batches to spread it over, a missing benchmark, the exact
benchmark boundary, negative margins and the clamp that stops a price going
negative, plus negative, blank and unparseable inputs — and asserts a set of
invariants over every one of them, including that no result field is ever `NaN`
or `Infinity`.

## Honesty about scope

This is an estimating tool, not a wage determination and not legal or tax advice.

- The benchmark is only as good as the figure you type in. Take it from your own
  current notification or wage order.
- Taxes and charges are **out of scope**: GST, VAT, income tax, marketplace
  commission, payment-gateway charges and shipping to the buyer are not included
  in any band. Add them on top of the band you choose.
- Seconds are treated as unsellable rather than as discounted B-grade stock.
- A price band is a starting point for a conversation, not a market price. What a
  buyer will pay depends on your craft, your market and your reputation; what the
  page can tell you is what a price costs *you*.

MIT licensed.
