---
description: "Ask synthetic buyers how they react to a product at a price."
argument-hint: "[product] [price] [question] [market] [buyers]"
---

Run a ProfileMap price research.

Ask for anything missing. Make sure the product's price is the one to test and its price basis says what the price buys, e.g. per item or 2-pack (update_product), then create_research_draft with type price_offer. Before starting, call get_research_quote, show the person the credits, the balance after and the expected time, and call start_research only after their explicit yes. Report buy, hold and no-buy counts and the price reasons buyers gave.

The person's words: $ARGUMENTS
