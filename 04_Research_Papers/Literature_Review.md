# Literature review

## Playing Card-Based RTS Games with Deep Reinforcement Learning (2019)
Tianyu Liu, Zijie Zheng, Hongchang Li, Kaigui Bian, Lingyang Song. IJCAI 2019. https://www.ijcai.org/proceedings/2019/0631.pdf
The paper studies Clash Royale and proposes SEAT, decomposing card selection and card usage with attention, trained by deep RL from scratch. This directly motivates factorized/hierarchical policies: choose a card then its use/placement. The paper is evidence of a research formulation, not proof a current public simulator or trained weights can be reused. Exact architecture/training details should be extracted from paper pages during deeper follow-up.

## Learning to Play Imperfect-Information Games by Imitating an Oracle Planner (2020)
https://arxiv.org/abs/2012.12186
This paper studies Clash Royale and Pommerman, using an oracle planner and a learned follower. The abstract reports learning planner behavior from a few hundred battles, contrasting with model-free methods' potentially enormous sample needs. Relevant if an approximate planning teacher can generate high-quality labels in a simulator. Limitations: depends on planner quality and privileged/model-based information; not equivalent to end-to-end pixel control.

## Scope
The papers support staged learning and action factorization, but do not settle current game fidelity, modern card complexity, or whether the hackathon accepts a simplified environment.


## Research boundary
During this continuation, the 2019 IJCAI primary PDF and 2020 arXiv abstract were reconfirmed as directly relevant. Exact layer sizes/hyperparameters and complete experimental tables have not yet been transcribed into this workspace; the current literature notes are methodological summaries, not a complete paper replication.


## Paper details from full primary PDF review
The 2019 SEAT paper is not a broad modern-game implementation. It reports a Lua Windows simulation, 8-card deck, **same deck for both players**, 15-round decision updates, 50 rounds/s and at most 240 seconds. Its state image is a 32?18 grid with health/class/faction channels plus hand-card features. The selection network outputs five Q values (four hand slots plus skip) and is trained with experience replay/target Q network. Card placement uses an attention/grid mechanism coupled to spatial activations and fixed card-specific placement rules; the paper's wording varies between ?not based on training? for the attention stage and processing trained selection CNN features, so do not describe placement as an independent learned coordinate policy. Reward: +2 per enemy unit removed, ?3 per played card, +20 enemy tower destroyed, ?30 own tower destroyed.

Evaluation is narrow: six agent pairings with 10 matches each; Table 2 reports SEAT win rates 90% vs aggressive rule-based, 90% vs defensive rule-based, and 70% vs decision-tree agent. All are artificial opponents in the authors' own simulator. The paper explicitly says only artificial agents were tested and different decks were future work. Therefore this is valuable proof-of-concept methodology, not evidence of robust live-game ability or current-game parity. It also provides no reason to reuse weights; our team can borrow the factorization idea and train its own model.
