# Codex Hackathon Submission

## Participant Name

Yue Liu

## Email

liuyuebb@gmail.com

## Project Title

ShopTalk: Voice Shopping for Any Shopify Store

## What Did You Build?

ShopTalk turns a natural-language request such as “find an organic Champagne under $100” into ranked, explainable recommendations from a real retailer, then sends the selected product into the retailer’s live Shopify and Shop Pay checkout. It is designed for shoppers who know what they want but do not want to navigate filters, product pages, and carts; judges should first run the default search and click the top recommendation to verify the real Flatiron Wines checkout handoff.

## Links For Judges

1. Live demo: [ADD PUBLIC DEMO URL]
2. 60-second walkthrough: [ADD VIDEO URL]
3. Source and build notes: [ADD PUBLIC REPOSITORY URL]

## How Did You Use Codex?

Codex was the end-to-end build partner, not a code autocomplete tool. It researched the live commerce landscape, tested five wine retailers, identified which were Shopify, probed Flatiron Wines’ public catalog/cart behavior, extracted real product metadata and variant IDs, and challenged the initial Chrome-extension architecture after discovering the judging requirement that nothing could require installation. Codex then designed and implemented the responsive voice interface, recommendation/ranking logic, typed fallback, spoken responses, and real Shopify cart-permalink/Shop Pay handoff; it also tested the judge journey, documented limitations, and drafted this submission around directly verifiable evidence.

## Current Status

Working now: public no-login interface, typed product requests, browser voice input/output where supported, ranked recommendations using real Flatiron product data, and real Shopify checkout handoff with the selected variant preloaded. Partial: the hackathon build uses a curated Flatiron catalog snapshot rather than the store’s entire inventory, and microphone support varies by browser. Payment remains in Flatiron’s secure Shopify/Shop Pay checkout; no starter code or prior product assets were used beyond public retailer product data.

## Confirmation

I understand that AI judges will evaluate only the submitted materials and may not run or install my project.
