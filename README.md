# Growth Audit: Metrix

**Live:** https://bterzic123.github.io/metrix-flow-rebuild/ · prototype: https://bterzic123.github.io/metrix-flow-rebuild/?view=proto

Metrix's Meta ads sell a ring size in 10 seconds. The first launch we recorded shows the ring sizer on the fifth welcome card, and nobody measures anything before the paywall. This audit rebuilds the first launch in Metrix's own design and prices: one question with your four photos, one real measurement, then your paywall headlined with what they measured. Three phones show three installs: your ring ad, your couch ad and App Store search.

## The five ideas

| # | Idea | Screen | Expected effect |
| :-- | :-- | :-- | :-- |
| 1 | Ask what they came to measure, and start there | Measure what? | CR +8–20% |
| 2 | Let them take one measurement before the paywall | Try it | CR +10–20% |
| 3 | Put their measurement in the paywall headline | Paywall | CR +15–20% |
| 4 | Show your 4.3 stars next to the plans | Paywall | CR +10–15% |
| 5 | Make the wait read their measurement back | Saved | CR +10–15% |

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps, not measured lift for Metrix.

## Where everything comes from

Screens, copy, photos and prices come from the Metrix iOS app as recorded on 4 December 2026 on an EU storefront: €9.99 a week after a 3-day free trial, or €69.99 a year (€1.35 a week), with your own SAVE 87% label. The rating (4.3 from 1.3K) and features come from the US App Store listing. The ads come from the Meta Ad Library. Nothing is invented: no discount, no timer, no outcome statistic.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Book a demo: https://calendly.com/d/cty4-37z-zqj
