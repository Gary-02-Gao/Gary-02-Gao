## Shiqi Gao

MSc student in Computer Science · City University of Hong Kong  
BEng in Artificial Intelligence · Harbin Institute of Technology

In recent independent projects, I have been studying when tool-using agents should gather more evidence, ask a person before acting, or stop—and how final-state metrics can hide flawed intermediate decisions.

### Research Notes

- **[When to ask before repeating an action](notes/tool-agent-recovery.md)** (*Tool-Agent Recovery*) — A server receipt confirms what already happened, not whether the user wanted a retry or a second operation (`720` timeout replays; `156` minimax clarification bounds).
- **[Where extra diagnostic cost comes from](notes/maintdx-iso.md)** (*MaintDx-ISO*) — Separating terminal repair regret from evidence-collection and stopping cost across `600` held-out troubleshooting cases, plus an audit of `7,744` reinforcement-learning trajectories where misquoted sensor readings still earned equal reward.
- **[Calibration and early exit under quality gates](notes/autoresearch.md)** (*AutoResearch*) — Answer-preserving per-item temperature projection (`42.4%` lower macro ECE on `2,029` held-out items) and stability-gated diffusion early exit (`20.1%` fewer sample-forwards on the same `97/128` correct items).

### Selected Repositories

- **[agent-post-training-portfolio](https://github.com/Gary-02-Gao/agent-post-training-portfolio)** — Why concise demonstrations (`8/8`) outperformed diagnostic history edits (`6/8`) in execution-verified refund sandboxes.
- **[TripPilot](https://github.com/Gary-02-Gao/TripPilot)** & **[industry-research-agent-portfolio](https://github.com/Gary-02-Gao/industry-research-agent-portfolio)** — Earlier engineering projects with runnable offline Python modules and unit test suites (`15/15` and `16/16`).
- **[robodojo-showcase](https://github.com/Gary-02-Gao/robodojo-showcase)** — Paired evaluation of $\pi_0$ (`4%`) and $\pi_{0.5}$ (`19%`) across `200` simulated robotics episodes, retaining the default horizon after validation (`0/10 vs. 0/10`).

---

*Across these projects, I framed the research questions, experimental controls, and trace audits, with AI tools assisting implementation and batch runs. Implementation code and locked evaluation items for ongoing drafts are kept in private repositories and can be shared upon request.*
