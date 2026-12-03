# Growth Audit — Bible Chat (v2)

**Live:** https://riddny.github.io/biblechat-flow-rebuild-v2/

Five ranked ideas for Bible Chat's current first-run flow. Each one comes with a clickable prototype of the onboarding and paywall, rebuilt in Bible Chat's own design. Only the order of screens changes. The art direction stays the same.

Open it on a phone: https://riddny.github.io/biblechat-flow-rebuild-v2/?open=proto

## The five ideas

| # | Idea | Screen | Potential outcome |
|:-:|:--|:--|:--|
| 01 | Give a second chance when they say no: Premium Monthly at $12.99, no trial, shown on close | Offer on close | ARPU +10–15% |
| 02 | Name their plan on the paywall, with its Day 1 art in the sun | Paywall | CR +15–20% |
| 03 | Ask for notifications after they start, with "On day 5, we'll check in" as the reason | After purchase | CR +10–15% |
| 04 | Read their answers back while it builds | Loader, plan | CR +10–15% |
| 05 | Put one of your reviews next to the price | Paywall | CR +10–15% |

Combined potential: up to +25% conversion to purchase and up to +30% ARPU.

## Grounding

Every price, rating, quote and feature line comes from Bible Chat's own published material:

- The App Store listing, including the in-app purchase list: Premium Weekly $4.99, Premium Monthly $12.99, Premium Yearly $39.99.
- The in-app screens of the live iOS flow: 4.9 stars, 40M+, the reviews, the plan "Clear Steps Into Scripture" and its day art.

Reviews are quoted word for word.

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps. They are not measured lift for Bible Chat.

## Run locally

```bash
python3 -m http.server 8921
```

Then open http://127.0.0.1:8921/
