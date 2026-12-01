---
description: "Ask synthetic buyers whether they would buy one product, and why."
argument-hint: "[product] [question] [market] [buyers]"
---

Run a ProfileMap buyer research.

Ask the person for anything missing (product, the decision question, the market, how many buyers). Register or find the product, confirm what get_product asks to confirm, then create_research_draft. Before starting, call get_research_quote, show the person the credits, the balance after and the expected time, and call start_research only after their explicit yes. Follow the study with get_research_status and report get_research_results with counts over their denominator.

The person's words: $ARGUMENTS
