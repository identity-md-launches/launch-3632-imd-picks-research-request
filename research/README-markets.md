# Markets handoff

[Read the Stage 2 markets report](specialist-markets.md).

Question: which relevant markets and publicly displayed prices can the final reviewer verify for the seven supplied 5 December 2026 events?

The report covers market availability/exclusions, 96 market rows containing 195 displayed outcomes, decimal odds and implied reciprocals, linked bookmaker sources, UTC retrieval windows, settlement and movement limitations. Four LaLiga scorer rows are retained as observed prices with unresolved settlement, not cleared offers. Representative NBA player lines cover each retained prop family; this is not an exhaustive player roster or an all-book price comparison.

Accepted quote retrievals span 2026-12-04 13:31:14–13:42:44 UTC. Bookmaker-issued quote times and betslip acceptance were not observed. The report flags the NBA start-time discrepancy and LaLiga Safe Sub inconsistency. It supplies no independent probability estimates, EV-based picks or final ranking; those belong to the subsequent reviewer.

Files are under `research/` because the assignment's final instruction excludes `artifacts/` from submission. Existing accepted files were preserved. No Git commit was made.

Local validation passed: seven event IDs/start times, 195 exact fractional-to-decimal/reciprocal calculations, quote/source/time/rule mappings, handicap and DNB boundary cases, final Agent section, and unchanged hashes for the pre-existing report and README. Manual checks compared retained quotes with the captured public-page text. These are self-checks, not independent evidence certification. Scratch scaffolding is not part of the deliverable.

