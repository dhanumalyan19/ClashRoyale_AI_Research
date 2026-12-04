# Risk assessment

| Risk | Likelihood/impact | Mitigation |
|---|---|---|
| Dataset license/provenance unclear | High / high | Do not use until terms and upstream rights are cleared |
| Simulator mechanics mismatch | High / high | Narrow scope, differential replay tests, label demonstration as simulator |
| Poor state perception | High / high | Begin structured-state offline; build annotated perception only for demo |
| RL fails to learn within time | Medium-high / high | imitation/planner bootstrap, fixed deck, simpler objectives |
| Hidden information leakage in simulator | Medium / high | observation audit; mask privileged state |
| Live automation violates rules | Unknown / high | check hackathon and Supercell terms; use offline demonstration |
| Hardware/data bottleneck | Medium / medium | profile throughput, shard data, compact models |


## Policy / terms risk evidence
Current Supercell Terms prohibit use of bots/automation software and the Safe and Fair Play policy describes automated gameplay scripts as prohibited third-party software, with permanent ban risk. That makes live account gameplay automation a high-severity project risk. An offline custom simulator, replay viewer, or policy that recommends actions without sending game inputs is the safer demonstration route, subject to hackathon rules and data rights.
