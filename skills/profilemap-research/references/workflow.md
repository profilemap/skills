ProfileMap asks synthetic buyers how they would decide about a seller's product, and why.
1. get_account: the person's workspaces and credits.
2. A product: create_product_from_url (a store page), or create_product_manually (name and price). Reading a page takes up to 10 minutes; poll get_product every poll_after_seconds. When get_product lists needs_confirmation, show those values to the person and confirm them with update_product (confirm: true).
3. create_research_draft: one decision question, the market, the buyer count, optionally a saved buyer template (list_buyer_templates). For two products use type ab_test with secondary_product_id.
4. get_research_quote, then show the person the credits, the balance after and the expected time. start_research only after their explicit yes.
5. get_research_status every poll_after_seconds, or tell the person ProfileMap emails them when the study ends. A client that supports MCP Events can subscribe to research.finished, product.ready and proposals.ready (events/list) and is called when they happen, instead of polling.
6. get_research_results, then list_buyer_responses for the buyers' own words. create_share_link gives a web report link.
