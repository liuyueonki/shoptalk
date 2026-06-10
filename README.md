# ShopTalk

ShopTalk is a no-install voice-shopping demo for Shopify. It helps a shopper describe the wine they want, ranks real Flatiron Wines products, explains the recommendations, and hands the chosen variant into Flatiron's live Shopify/Shop Pay checkout.

## Judge flow

1. Open `index.html` through the public demo link.
2. Press **Find my wine** with the default query: `Find an organic Champagne under $100`.
3. Review the ranked recommendation.
4. Press **Shop at Flatiron** to verify that the real product is preloaded into Shopify checkout.
5. Optional: allow microphone access and speak a request.

## Scope

- No login, install, backend, merchant integration, or private Shopify API.
- Static catalog snapshot generated from Flatiron's public Shopify product endpoints.
- Browser speech recognition and speech synthesis.
- Deterministic ranking across price, grape, region, farming practice, pairing, and style.
- Universal Shopify cart permalink pattern; Flatiron Wines is the configured demonstration store.

## How Codex was used

Codex acted as product strategist, platform researcher, data engineer, frontend developer, QA engineer, and submission editor. It:

- Verified five wine retailers and identified Flatiron Wines and 67 Wine as Shopify stores.
- Probed Flatiron's live Shopify catalog, product, cart, and checkout behavior.
- Extracted real product metadata, inventory, images, prices, tags, and variant IDs.
- Reduced the original extension architecture to a judge-accessible static experience after reading the hackathon requirements.
- Designed and implemented the responsive voice interface and deterministic recommendation engine.
- Connected recommendations to real Shopify cart permalinks and Shop Pay handoff.
- Tested the demo flow and prepared the final submission language.

## Current limitations

The catalog is a curated snapshot rather than Flatiron's entire live inventory. Voice recognition depends on browser support, so every flow has a typed fallback. Checkout and payment remain on the merchant's secure Shopify checkout.
