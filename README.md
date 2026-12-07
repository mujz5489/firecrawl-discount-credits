# firecrawl discount code: which codes still work, what 10% saves in dollars, and why credits decide your bill (full plan table)

The only Firecrawl discounts with an official page behind them right now are **NATE10** (10% off your first purchase, typed into the checkout field) and **NATE** (1,000 free credits, redeemed under Settings → Billing). Students with an academic email get the better end of the deal: **STUDENTEDU** drops 10,000 credits into the account, which beats any percentage off. The 50%-off codes that coupon aggregators attach to Firecrawl have no official source I could verify, and at least one of those pages contradicts its own description of the offer.

What follows is the part that actually changes your bill: what 10% is worth on each plan in dollars, whether the free tier already covers your workload, and the per-page credit rules that decide whether a $19 Hobby plan stays $19.

> **Short version:** don't buy yet. The free plan gives 1,000 credits a month with no credit card, and NATE adds another 1,000 once. If your workload already clears that, NATE10 takes 10% off the first invoice on any plan. 👉 [See the current plans and start free](https://firecrawl.link/frvps)

## Every Firecrawl discount that checks out

| Code or offer | What you get | Who qualifies | Where to enter it |
| --- | --- | --- | --- |
| **NATE10** | 10% off your first purchase, any plan | New customers | Checkout field |
| **NATE** | 1,000 free credits | Anyone with an account | Settings → Billing |
| **STUDENTEDU** | 10,000 credits, ongoing | Students with a valid academic email | Settings → Billing |
| Free plan | 1,000 credits every month, no card | Anyone | Automatic at signup |
| Partner referral discount | 10% off the first invoice, no code | New customers arriving through a partner link | Applied automatically at checkout |

NATE10 and NATE both come from Firecrawl's own partner page with Nate Herk, which lists them side by side and notes that partner access includes all API endpoints with no restrictions.

STUDENTEDU became a public code on November 14, 2026. Eligibility is narrow: an academic email, enrollment at a college, university or accredited program, and use for educational or personal projects. If you qualify, take this route before you look at any percentage discount. 10,000 credits is ten free months of the free plan.

The last row needs a caveat because it works differently. One official Firecrawl partner applies 10% automatically when you arrive through its referral link, with no coupon field involved, and states it verified the link and partner terms on November 14, 2026. That discount touches the first paid invoice only; renewals bill at list price. This is a second distribution mechanism, not a contradiction of NATE10. Firecrawl does have a checkout code field, which is exactly where NATE10 goes.

Treat aggregator listings with suspicion. Codes advertised at 50% off, or codes labelled "members only" with zero verifications, have no page on Firecrawl's site supporting them. A discount that large on a usage-priced API would be widely discussed; none of it traces back to the company.

## All six plans, with the numbers Firecrawl publishes

Prices are in USD, from the pricing page marked effective September 4, 2026. Annual figures are the per-month equivalent of a single yearly payment.

| Plan | Monthly | Annual (per month) | Credits per month | Best for | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | Testing an idea, light scraping | [Start free](https://firecrawl.link/frvps) |
| Hobby | $19 | $16 | 5,000 | One developer, a few hundred pages a month | [Get Hobby](https://firecrawl.link/frvps) |
| Standard | $99 | $83 | 100,000 | Small team, JSON extraction, recurring crawls | [Get Standard](https://firecrawl.link/frvps) |
| Growth | $399 | $333 | 500,000 | Agency or data team running continuous jobs | [Get Growth](https://firecrawl.link/frvps) |
| Scale | $749 | $599 | 1,000,000 | Heavy crawl volume, needs rollover | [Get Scale](https://firecrawl.link/frvps) |
| Enterprise | Quoted | Quoted | Custom | Compliance, volume commitments | [Request pricing](https://firecrawl.link/frvps) |

Three things sit under that table and matter more than the sticker price.

Annual totals are billed once: $190 for Hobby, $990 for Standard, $3,990 for Growth, $7,190 for Scale. That works out to 16.7% off monthly billing on the first three tiers and 20% on Scale.

The free plan is rate-limited as well as capped: 10 requests a minute for scrape, search and map, 2 a minute for crawl and agent, 2 concurrent pages. When the 1,000 credits run out, requests return HTTP 402 until the monthly reset on the 1st. There is no pay-as-you-go on Free, so there is no way to spend your way past the wall.

Unused credits roll over on one plan only. Firecrawl's billing documentation limits that to annual Scale, for one month. Hobby, Standard and Growth start each cycle at their plan allowance, and credits bought on top of the plan do not carry forward either.

## What 10% is actually worth on each plan

| Plan and billing | First invoice | NATE10 saves |
| --- | --- | --- |
| Hobby, monthly | $19 | $1.90 |
| Standard, monthly | $99 | $9.90 |
| Growth, monthly | $399 | $39.90 |
| Hobby, annual | $190 | $19.00 (if the code applies to annual billing) |

The coupon is small next to the billing choice. Hobby on annual billing costs $190 against $228 for twelve monthly payments, a $38 difference. Standard annual is $990 against $1,188, saving $198. Growth annual saves $798, and Scale annual saves $1,798 against $8,988.

Firecrawl's partner page says the code saves you 10% on any plan but does not state whether it stacks with annual pricing. Budget as if it does not, and treat any extra $19 on a Hobby annual purchase as a bonus rather than a plan.

One more comparison worth running: Hobby's effective rate is $3.80 per 1,000 credits on monthly billing, $3.17 on annual. Standard drops that to $0.99, Growth to $0.80, Scale to $0.75. If you are near the Hobby ceiling, a 10% coupon on Hobby is worth less than the rate improvement from moving up a tier you actually need. 👉 [Compare the per-credit rate on each plan](https://firecrawl.link/frvps)

## When the free tier is the entire answer

1,000 credits is not a demo allowance. It buys:

- 1,000 pages as plain Markdown
- 200 pages as structured JSON
- about 90 PDFs of 10 pages each
- 500 searches returning 10 results, without opening them
- 83 searches that return and scrape 10 pages each
- 500 minutes of code-driven browser sessions
- 33 requests to x.com

A documentation refresher, a weekly price check on a few dozen pages, or a prototype RAG pipeline fits inside that with room to spare. Add NATE's 1,000 credits and you have two months of free-plan volume in one account before you pay anything. 👉 [Create the account and redeem NATE under Settings → Billing](https://firecrawl.link/frvps)

## Where credits disappear: the rules that don't fit in a one-line price

A credit equals one page only on the plainest request. Everything else is a surcharge, and the surcharges stack.

**Per-page options add 4 credits each.** JSON output, asking a question about the page, highlights, audio, video, PII redaction and the optional prompt-injection check all cost +4 per page. A JSON scrape is therefore 5 credits per page, and 6 if you add zero data retention. This is the single biggest driver of surprise bills: the same 100,000-credit Standard plan holds 100,000 Markdown pages or 20,000 JSON pages.

**Failed pages still bill.** A 403 or 404 that returns a document costs 1 credit. Firecrawl's billing docs put it plainly: what decides the charge is whether Firecrawl returned a document, not whether the target site returned a successful status code. A request that returns nothing costs nothing.

**Cached pages bill at full price.** A page served from Firecrawl's cache is charged like a fresh fetch.

**PDFs bill per page.** The docs describe 1 credit for the scrape plus 1 per PDF page. An author who ran 11 test requests against the public billing docs in November 2026 found 9 matched exactly and a 6-page PDF came in at 6 credits rather than the documented 7. Test one of your own files before budgeting a large batch.

**Search is billed in blocks of ten.** 10 results cost 2 credits; 11 results cost 4 because the charge rounds up. Scraping the results adds the per-page scrape cost on top, so 100 searches that each return and scrape 10 pages cost 1,200 credits, not 200.

**Browser sessions bill by the minute with a one-minute minimum.** Code-driven Interact sessions cost 2 credits a minute; prompt-driven sessions cost 7. Zero data retention adds 2 more per minute.

**Agent runs are the wildcard.** Five runs a day are free, then usage-based pricing applies. Firecrawl's docs say most runs consume a few hundred credits, and the default cap is 2,500 credits, which is two and a half free months in a single run.

**Hosted MCP calls have a daily allowance nobody publishes.** The pricing page, billing docs, rate-limit page and MCP docs all omit its size. The same author recorded 2,351 credits of work between November 1 and 19 while the balance panel reported 1,000 granted and 1,000 used, and a single test search at zero balance was refused with a message explaining that hosted MCP calls spend a daily allowance first and then team credits.

Six controls, in the order I would set them:

1. Put a spend limit on the API key an agent uses, counted in credits per day, week or month.
2. Always pass an explicit `limit` to crawl. Without one the default ceiling is 10,000 pages.
3. Set `maxCredits` on agent runs. A developer on Firecrawl's issue tracker reported 100 credits gone in 60 seconds with no output written.
4. Ask for Markdown unless you genuinely need typed fields. JSON costs five times as much per page.
5. Keep browser sessions short. Two sessions in that same 30-day account cost 98 credits.
6. On a paid plan, set the monthly pay-as-you-go cap in whole multiples of $5. Enter 0 to stop at the plan allowance; leave it blank and there is no ceiling.

## Policies to read before you enter a card

Firecrawl's terms, revised October 7, 2026, say: "We do not provide refunds for any reason on our Services." There is no trial period to fall back on either, so the free plan is your trial.

Upgrades take effect immediately at the new plan's full price, with no proration, and the billing cycle restarts from that day. Unused credits from the old plan move across. Downgrades wait for the renewal date.

Invoices are issued in USD regardless of your billing address or payment method.

Hobby also sells through AWS Marketplace as a 12-month contract at $192, two dollars more than buying direct for $190. The convenience of consolidated cloud billing is the only thing that extra $2 buys.

## Pick by workload, then apply the code

Solo developer validating a scraper: stay on Free, redeem NATE, and revisit when you hit 402 twice in a month. 👉 [Start with the free 1,000 credits](https://firecrawl.link/frvps)

One developer past the free tier, mostly Markdown: Hobby at $19, NATE10 at checkout, and pass `limit` on every crawl.

Anything JSON-heavy: count pages at 5 credits, not 1, then choose between Hobby and Standard. Standard's $0.99 per 1,000 credits is the first real step down in unit cost.

Agency or data team with scheduled jobs: Growth, annual billing, spend caps on every key an agent can reach.

Two things to confirm at checkout: whether the account is genuinely a first purchase, since NATE10 applies to the first invoice only and renewals return to list price, and whether the annual commitment fits a workflow you have run for at least a month. The coupon is worth $1.90 on Hobby. The billing decision around it is worth hundreds.
