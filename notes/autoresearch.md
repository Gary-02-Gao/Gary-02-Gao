# Calibration and Early Exit Under Quality Gates

[← Back to profile](../README.md)

Post-hoc confidence calibration and early-exit decoding are only useful in practice if they preserve the base model's actual predictions. Across `11` two-track empirical LLM studies, I defined task formulations, baselines, and strict held-out quality gates before accepting any candidate method.

## Selected findings and retained negative result

| Study | Model & held-out evaluation | Result under quality gate |
| --- | --- | --- |
| **DACA** (label-free answer-preserving calibration) | `Qwen2.5-7B` & `Qwen2.5-7B-Instruct` cached logits across `2,029` held-out items | Replaced an inconsistent `Brier = 0` target on fixed wrong answers with 10-bin equal-width ECE; per-item positive temperature projection lowered two-domain macro ECE from **`0.09508` to `0.05476` (`-42.4%`)** vs. global temperature scaling without altering any predicted answer. |
| **DUS** (stability-gated diffusion early exit) | `LLaDA-8B-Instruct` on `128` GSM8K confirmation items | Cross-step prediction stability and EOS-prefix early stopping preserved **`97/128` item-by-item parity** while reducing mean sample-forwards from **`128` to `102.29` (`-20.1%`)**. |
| **CCD** (candidate diffusion decoding variant) | `Dream-v0-Instruct-7B` held-out quality gate | Degraded held-out accuracy (`2/16 → 1/16`); **rejected at the quality gate and retained as a negative result**. |

---

*Role & scope: I defined the optimization targets, baselines, and acceptance gates across the 11 studies and reviewed experimental artifacts from dual-track runs.*
