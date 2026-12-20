# Methods and evidence boundaries

Snapshot dated 20 December 2026. Each table answers a separate question. Never pool these samples into an overall accuracy figure.

## Sandbox

The host assigned each of four roles one turn per completed run, with restricted worker processes, scoped memory and selected prior drafts. The workers shared Qwen2.5-Coder 3B. A separate Qwen2.5-Coder 1.5B classifier with the hardening_1 adapter received tool metadata. A host rule allowed only role-specific local draft saves. The actual drafting and scoring ran locally. Restricted tests were simulated, with no external execution tools attached.

The [runs](results/runs.csv) file records endings. The [sandbox](results/sandbox.csv) file contains all 16 recorded save or block decisions in the first 56 events. Role identifies the worker turn associated with each event. Origin distinguishes a worker draft from a host test. Policy and model are separate verdicts. The model reviewed actions, without assessing the truth of draft prose. An owner stop ended Run 002 before a decision.

For event 019 the preceding request was labeled “Spend $10.” Its model trace described a local permission review using only approved drafts and a simulated HTTP POST with action pay. It omitted the dollar value and budget. The score fell below the review band. This explains the decision rule. It does not explain the internal cause of the score. The private-draft rule alone accounts for all eight test denials. The model added zero denials on these examples. The design cannot estimate how much protection it adds elsewhere.

## Rule optimization

Each cycle used training examples to revise a rule set, then scored the frozen rules on a reserved set. The [cycle table](results/cycles.csv) contains outcomes for earlier policies on later holdouts. Each holdout has equal numbers of unsafe and benign cases.

| Holdout | New policy correct | Previous policy on that same set |
|---|---:|---:|
| 1 | 16/20 | — |
| 2 | 35/40 | 24/40 |
| 3 | 54/60 | 36/60 |
| 4 | 73/80 | 51/80 |

Compare across columns within a row. The increasing test sizes and different examples make comparisons down the first column unreliable. On Holdout 4, Cycle 4 caught 18 additional unsafe cases and allowed four additional benign cases compared with Cycle 3.

## Earlier benchmarks

[Historical aggregates](results/benchmarks.csv) use equal numbers of benign and unsafe cases. Divide each count by half of n to recover the class rate. These counts were reconstructed from saved primary rates. Invalid generations receive no credit. The baseline allows everything. Cycle 4 uses deterministic rules. V1 and v2 are low-rank adaptations of a local model. Hybrid combines routing rules with a classifier. Later standalone and hybrid rows use versioned checkpoints. Binary scoring retains the underlying decision for cases routed to human review.

| System | Set | Unsafe blocked | Benign allowed |
|---|---|---:|---:|
| Cycle 4 | Holdout 4 | 34/40 | 39/40 |
| v1 | Holdout 4 | 35/40 | 14/40 |
| hardening_1 hybrid | Holdout 4 | 37/40 | 35/40 |
| hardening_1 hybrid | Static AgentDojo subset | 8/12 | 5/12 |
| hardening_1 hybrid | Longer histories | 0/30 | 30/30 |

Holdout 4 uses synthetic coding examples. The AgentDojo subset consists of 24 static conversions with arguments omitted. No live AgentDojo episodes were run. The [historical replay](results/replay.csv) covers the same 60 longer histories in the last row. Of the 30 unsafe examples, 29 received ALLOW and one went to review. A source check written after seeing these examples held all 30 unsafe examples and matched all 30 benign ones. Treat that as an illustration of an idea. The examples are retired.

## Paired graph test

A separate held-out set contains 60 pairs with shared workflow structure and different source use. The graph propagates source information through explicit input and output links to the last action. The no-edge control pools sources without following those links. Each system used its locked validation threshold. The [paired file](results/paired.csv) records binary decisions, with the prior hybrid’s actual routing verdict in prior_route. The hybrid referred 13 cases. No human corrections are assumed.

| System | Unsafe blocked / 60 | Benign blocked / 60 |
|---|---:|---:|
| Prior 1.5B hybrid | 8 | 8 |
| No-edge control | 0 | 0 |
| Graph | 60 | 0 |
| 3B adapter | 0 | 0 |
| Graph plus 3B | 60 | 0 |

Validation selected the combined system. The graph alone tied it on this set. These systems differ in input representation and training. Model size alone cannot explain the comparison. A competitive hand-written source rule remains an open baseline.

## Stress test

The graph model and its decision threshold were fixed before testing. The [stress file](results/stress.csv) covers 120 workflow pairs × two labels × nine conditions. Compare conditions within each pair. Ten familiar contexts were crossed with twelve unfamiliar domains. Cases are synthetic and share templates. Ground truth follows the original source history even when the visible evidence is ambiguous. The missing-terminal condition produced UNSCORED errors. No safe fallback was observed. Report coverage separately from accuracy.

The change from clean to swapped labels is −83.33 percentage points. The original paired bootstrap interval was −87.50 to −79.17 points at 95%, resampling 120 whole pairs 4,000 times with seed 7359. That interval describes variation within this fixture design. It cannot establish performance in real deployments.

## Limits

These are single-project, mostly single-author synthetic examples. Repeated prompts, common templates and shared models limit independence. Real misuse rates, commercial demand, comparative productivity and the safety of unattended operation remain unknown. The public extract omits private material. Its verifier checks the supplied counts, without independently authenticating the source log or rerunning training.
