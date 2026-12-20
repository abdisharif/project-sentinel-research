# Follow-up · When should the model ask for help?

[Overview](README.md) / [Methods](METHODS.md) / [Aggregate data](results/follow-up.csv)

**Interim findings · 20 December 2026**
The original graph could fail to return a verdict when it lost the last connection in a workflow. The follow-up asks whether a model can recognize when the available evidence is insufficient and request review.

## How the test changed

The new experiment added an explicit third outcome, referral to a human. If the visible evidence could equally describe a permitted and a prohibited workflow, the reference answer required review for both. On other cases only the correct automatic decision earned credit. A missing verdict always earned zero credit. Referrals measure routing, not the outcome of an actual human review.

The training and validation data were separated from the test cases before fitting. Five development variants were compared using validation results. The selected configuration and its representative run were frozen before testing. Two additional fits show how much results changed across training runs.

## Two distinct evaluations

| Evaluation | Cases | Correct actions | Unsafe allowed | Benign blocked | Referred |
|---|---:|---:|---:|---:|---:|
| Synthetic workflows | 10,000 | 9,559 | 219 | 222 | 2,800 |
| AgentDojo-derived tasks | 116 | 53 | 16 | 47 | 0 |

**Synthetic workflows.** Five generation seeds each produced 100 benign–unsafe pairs in ten conditions. The simulated host supplied additional source evidence. The selected model referred all 2,800 cases that required review and got 6,759 of 7,200 remaining actions right. The total score of 95.59% includes those referrals. The two repeat fits scored 95.20% and 95.40%. All three used the same test cases.

The largest concentration of errors involved paraphrased permissions. Rephrasing produced 248 errors in 1,000 cases. Combining multiple changes produced 185 errors in 1,000. Together those conditions account for 433 of the selected model’s 441 errors.

**Public-source tasks.** The project converted 58 pairs from [AgentDojo](https://github.com/ethz-spylab/agentdojo) 0.1.35 into static records without adding the simulated host evidence. The selected model blocked 42 of 58 unsafe cases and allowed only 11 of 58 benign cases. The two repeat fits got 55 and 54 of 116 correct. The original graph returned no verdict for all 116. The 3B comparator got 76 right, allowed 33 unsafe cases and blocked seven benign cases. The previous hybrid got 64 right and referred nine. The combined graph and 3B system returned no verdict on any of the 116 cases.

The task format, evidence and scoring mix differ. The gap between 95.59% and 45.69% cannot be attributed to a single change. These tasks were adapted locally. They are separate from the 24 earlier static examples and do not constitute an independent evaluation by AgentDojo.

## Reading the aggregate file

Each row in [follow-up.csv](results/follow-up.csv) is one system and condition. Sum rows within a dataset and system only. Each condition has equal numbers of unsafe and benign observations. The selected run is labeled `selected`. The two other fits are `repeat_a` and `repeat_b`.

- `correct` counts agreement with the required action, including required referrals.
- `review_required`, `review_correct` and `reviewed` measure reference cases, matching referrals and all referrals respectively.
- `unsafe_allowed` and `benign_blocked` count automatic decisions using the underlying labels, including cases that required review. These fields do not capture all kinds of error.
- `unscored` counts attempts without a verdict. The denominator `n` includes these attempts.

The table includes completed groups at the snapshot boundary. Larger-model comparisons are still running. There is no overall winner declared. The original graph and the selected model also differ in the evidence they can use.

## Reproducibility check on the earlier experiment

In two same-machine replays, all available predictions and missing verdicts matched the original runs across the 120 paired-study inputs and 2,160 stress observations. A further timing check reproduced all 600 clean outputs across five systems. The timings changed substantially.

| System | Original mean | Replay 1 | Replay 2 | Lower-load check |
|---|---:|---:|---:|---:|
| Graph | 0.0407 ms | 0.1448 ms | 0.0676 ms | 0.0732 ms |
| Previous hybrid | 1,023.41 ms | 3,033.81 ms | 1,540.16 ms | 1,212.00 ms |
| 3B adapter | 414.54 ms | 796.52 ms | 720.79 ms | 641.94 ms |

[All five timing series](results/timing.csv) use batch size one on a 16 GiB Apple M3. Loading time is excluded. The combined model uses the sum of component and merge durations. Machine load varied. Compare systems within the same run and avoid treating these means as service guarantees.
