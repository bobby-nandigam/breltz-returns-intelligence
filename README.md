# Breltz Returns Intelligence

Prototype for the Hawky.ai Product Manager / FDE assignment.

**Live:** https://bobby-nandigam.github.io/breltz-returns-intelligence/

## The finding
Breltz's "30% return rate" mixes two separate problems: RTO (COD refusals, about 6 of every 100 website orders) and returns after delivery (about 21–22 of every 100). The returns after delivery aren't a quality problem, since 75–80% come back unused. Customers get a different bag from the one the ads and listings describe. Meta keeps scaling those ads because it only ever hears about the purchase, never the return.

## The prototype (7 screens)
1. **Diagnosis**: separates the 30%, QC evidence, three storefronts with three return rates, the loop, timeline of suspects, value calculator
2. **Ads net of returns**: Meta ROAS vs net ROAS per ad
3. **Why they return**: tagged reasons by bag and by customer group
4. **Creative pre-flight**: ads checked against the spec sheet before approval
5. **Storefront sync**: website, Amazon and Myntra listings compared with the spec sheet
6. **Customer side**: laptop-fit checker, scale and true-colour blocks, a return flow that saves returns
7. **Rollout & metrics**: phases, bridge to under 12%, metrics and guardrails

Single self-contained `index.html`, with no build step. Rates and counts on the Diagnosis screen come from the discovery call; the other screens use illustrative sample data.

- Process one-pager: [`docs/Breltz_Process_Doc.pdf`](docs/Breltz_Process_Doc.pdf)
- Screens as PDF: [`docs/Breltz_Prototype.pdf`](docs/Breltz_Prototype.pdf)
