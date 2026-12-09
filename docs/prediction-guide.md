# Reading match predictions

This guide explains the estimates shown by NRL Try Predictor. The implementation details are in [`backend/model.py`]; the [model factors reference](model-factors.md) lists the inputs and adjustments.

## Player try percentage

A player's try percentage is the model's estimated chance that the named player scores a try in that match. It combines a position baseline with player history, team attack and opposition defence, and match context such as venue, weather, rest and interchange minutes. Historical calibration can adjust the result when the model has enough data.

Treat each percentage as an individual estimate. Players can score in the same match, so player percentages are not shares of a total and do not add up to 100%. When a player has fewer than three recorded games, the model uses a neutral player-history factor relative to their position.

## Team win percentage

The home and away win estimates are complementary: together they total 100%. The model uses recent form, points difference, margin-weighted results, head-to-head history, venue and season record. Rest, bye-week and early-season adjustments are applied when the match context is available.

The displayed scoreline is a separate projection based on recent and season scoring and conceding averages. It is rounded to even points and can be reduced for wet weather or heavy ground conditions. It is an estimate, not a promised result.

## Reading the estimates responsibly

- These are estimates from historical match data, not guarantees or betting advice.
- The amount of history differs between players, teams and venues. Early-season estimates receive a discount because less current-season data is available.
- Some situational adjustments are skipped when season or round context is unavailable.
- Use the [accuracy page](/accuracy) to review past performance alongside the sample size; a short run of results is not enough to establish model quality.
- For the metrics and guardrails used to assess model changes, see the [2026 model review](model-review-2026.md).

