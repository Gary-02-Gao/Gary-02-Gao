# Where Extra Diagnostic Cost Comes From

[← Back to profile](../README.md)

In sequential equipment troubleshooting, an agent can recommend the right repair for the observations it collected and still lose money overall—either by stopping too early, paying for low-value checks, or misquoting sensor readings in its written rationale.

## 1. Cost decomposition against an exact planner (600 locked test cases)

`MaintDx-ISO` simulates sequential fault diagnosis across `10` equipment classes (`6` seen in training, `4` held out; `600` locked test cases) with an exact dynamic programming (DP) oracle. On the `600` locked test cases at inspection fee `20`:

![Mean cost per case on 600 locked MaintDx-ISO test cases](../assets/maintdx-cost.svg)

- **Imitating DP trajectories directly (`SFT`)** raised mean test cost from `71.50` to `97.60`: copying expert actions without tracking latent fault posteriors failed on unseen equipment classes.
- **Providing an external Bayesian posterior tool** cut `Qwen3-8B` test cost to `48.06`. Given the evidence collected when the model decided to stop, its terminal action matched the Bayes-optimal choice in **`579/600` cases** (while **`343/600`** matched full DP in both stopping timing and terminal action).
- **Where the remaining gap sat:** Fixing the model's collected observations and replacing only its final decision saved `1.20` cost units per case, leaving `10.54` units vs. exact DP (`36.32`) to evidence collection and stopping—still trailing the simple fixed baseline of always inspecting (`39.85`). In transfer tests on `300` simulated Azure PdM alarms, fixed four-channel telemetry without field dispatch (`29.40`, vs. `64.40` with no telemetry or test) likewise set a strong non-LLM baseline.

## 2. Misquoted sensor readings in reinforcement learning (`7,744` trajectories)

In a follow-up audit comparing sensor values cited in agent reports against values actually returned by the simulator across `7,744` action sequences from two GRPO runs, I found `61` groups of trajectories matched on task, observed readings, tool fees, and final repair decision that differed in citation accuracy. Within every group, outcome-and-cost rewards were identical even when a report inverted a normal sensor reading into an abnormal one—showing how outcome-only rewards allow inaccurate evidence citations to free-ride on sound terminal decisions.

---

*Role & scope: I designed the benchmark structure, baselines, negative controls, and trace audits; AI tools assisted with simulator/training implementation and batch runs. Simulator code and locked evaluation items are kept private while manuscripts are in preparation.*
