After a study: get_improvement_proposals shows what proposals cost (an offer token valid for 5 minutes) and any proposals already bought.
Buying them spends credits: show the person the price and call buy_improvement_proposals only after their explicit yes. They take a few minutes; check again with get_improvement_proposals.
test_proposal turns a proposal into an A/B draft (current product against the proposed change) that starts through get_research_quote. Applying a change to the product itself is done on the study's web page.
record_followup_decision saves the person's choice on a proposal: hold it, or restore a held one.
prepare_recheck asks one group of buyers again: pick a recheck_candidates entry in get_research_results whose can_recheck is true and pass its candidate_id, plan_digest and the result_version. retry_research retries a failed study and reserves the unanswered buyers' credits again (unused ones return), so it needs the same yes.
