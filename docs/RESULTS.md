# Reference Results and Interpretation

## Main finding

The IECI was positive at group level in unseen participants, an unseen bilateral
task and the external Chang2025 cohort. This supports the feasibility of
measuring movement-specific MI-ME correspondence with a matched-minus-mismatched
within-subject score.

## What was not established

The trained encoder did not consistently outperform the untrained architecture
or band-power baseline across cohorts. Individual-level reliability was low, and
the prespecified development gate was not passed. Therefore, the results do not
establish:

- superiority of contrastive learning over every alternative;
- reliable individual-level measurement;
- clinical or rehabilitation biomarker validity;
- universal cross-dataset generalization.

Contrastive learning remains the prespecified representation-learning mechanism
of the proposed framework. The study evaluates how it behaves here; it does not
claim that contrastive loss is universally superior.

## Where to find the evidence

| Evidence | Repository location |
|---|---|
| Architecture and IECI definition | `results/reference_run/figures/Figure_0_architecture.*`, `Figure_1_IECI.*` |
| Participant distributions | `Figure_2_individual_distributions.*` |
| Random-initialization controls | `Figure_3_random_initializations.*` |
| Reliability | `Figure_4_reliability.*`, `Table_3_reliability.*` |
| Unseen-task transfer | `Figure_5_task_transfer.*` |
| Split-half agreement | `Figure_6_split_half_agreement.*` |
| Training behavior | `Figure_7_learning_curves.*` |
| Main performance | `Table_1_performance.*` |
| Learned increment | `Table_2_learned_increment.*` |
| Ablations and sensitivity | `Table_4_ablations.*`, `Table_5_sensitivity.*` |
| Quality control | `Table_6_QC.*`, `results/reference_run/audits/` |

All claims should be framed as exploratory feasibility findings. Proper
field-level clinical validation requires paired patient MI/ME EEG, established
motor-function outcomes and longitudinal rehabilitation follow-up.

