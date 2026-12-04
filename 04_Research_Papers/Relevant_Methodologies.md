# Relevant methodologies

- **Factorized policy (SEAT)**: separate card selection from card placement/use; reduces flat action complexity and can encode card-specific action semantics.
- **Oracle planner imitation**: generate action labels by search/planning, train a compact student policy, then improve via self-play/RL. Helps avoid unguided exploration if simulator supports lookahead.
- **Recurrent policy**: relevant because opponent deck/intent and hidden hand order create partial observability; history can summarize observations, but recurrence alone does not reveal hidden state.

Follow-up needed: extract exact network sizes, reward details, game versions, and evaluation protocol from both papers and compare against chosen simulator APIs.
