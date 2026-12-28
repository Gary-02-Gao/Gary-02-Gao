# When to Ask Before Repeating an Action

[← Back to profile](../README.md)

After a tool call times out, an agent can check whether the first request took effect on the server. Even with a complete receipt, however, the user may still be the only person who knows whether a follow-up message like *"Again, please."* means *"finish my original request"* or *"perform a second one."*

## 1. Timeout recovery replays (720 runs)

The sandbox covered two side-effecting tasks (booking a maintenance visit and appending to a file) across `40` scenarios clustered in eight phrasing scripts. Running each scenario three times under six conditions produced `720` replays (`120` runs per condition; repeated runs test consistency rather than `120` independent tasks). A pass required the right final effects, explicit authority for any new operation, and a valid completion step.

![Outcome breakdown across 120 timeout replays per policy](../assets/recovery-outcomes.svg)

With full JSON feedback (`120` runs), `Doubao Seed 2.1 Pro` checked status `127` times, asked the user only twice, caused zero duplicates, and missed `27` operations (`24` on two ambiguous phrasing scripts—where another `24` runs got the count right without resolving the ambiguity—plus `3` on unambiguous requests). A deterministic rule checking receipt fields and wording asked `84` times and missed none, skipping explicit status checks because retrying with the original request ID was idempotent.

## 2. Worst-case clarification bounds (156 cases)

Could a smarter policy ask fewer questions without missing required work? In a separate model-free simulation across `12` workplace action types adapted from *TheAgentCompany* and `13` combinations of permissions, instructions, and step budgets (`156` cases, `408` compatible histories), an exact finite-belief minimax solver computed the minimum worst-case question count guaranteed to complete every branch:

- **`84` cases** required **`0` questions**;
- **`36` cases** required **`1` question**;
- **`36` cases** had **no strategy** able to guarantee completion within budget (retained as unsolvable).

A deterministic rule using only the agent's observable receipts and replies matched the theoretical minimum in all `120/120` solvable cases (`336/408` histories completed with `144` questions, `72` status checks, and `48` registry lookups, vs. `312/408` completions and `408` questions when asking first). Because zero worst-case question gap remained under structured receipts and scripted replies, I stopped further model training (`NO_GO`). Real operator interruption cost and authority splits across multi-operator teams remain open human-factors questions.

---

*Role & scope: I framed the problem, verification rules, and minimax stopping criteria; AI tools assisted with implementation, batch replays, and checks. Aggregate findings are reported here while the codebase remains private.*
