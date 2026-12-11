# FlyRank Content Refresh: Which Pages Should Be Reviewed First?

Content teams can't review every page. This project predicts which pages will lose
search impressions (a drop of more than 20% in the next two months) and turns that
into a ranked review queue with reason codes and suggested actions.

## Approach
- **Data:** FlyRank pseudonymized warehouse. Features from Jan–Feb 2026, label from Mar–Apr 2026.
- **Model:** Random Forest on 14 search, engagement, traffic and page features.
- **Baseline:** a rule based on page age and CTR compared with pages at the same position.
- **Ranking:** decline probability, number of weakness signals, and page traffic.

## Results (client-grouped split)

| Method        | Precision@100 | Precision@200 | Precision@500 | ROC AUC |
|---------------|---------------|---------------|---------------|---------|
| Baseline rule | 0.470         | 0.420         | 0.470         | 0.645   |
| Random Forest | 0.880         | 0.835         | 0.748         | 0.685   |

## Notebooks

| Notebook | What it does |
|---|---|
| [Baseline](notebooks/w04_baseline_score.ipynb) | Rule-based page score |
| [Model](notebooks/w05_model.ipynb) | Features, label and Random Forest training |
| [Validation](notebooks/w06_validation_audit.ipynb) | Client-grouped split, leakage check, comparison with baseline |
| [Action playbook](notebooks/w07_action_playbook.ipynb) | Reason codes, actions and final ranked queue |

## How to run
1. Open the notebooks in Google Colab.
2. You need a Hugging Face token with access to `FlyRank/internship-warehouse`.
3. Run `w04_baseline_score` first: it saves `baseline_action_score.csv` to your
   Google Drive, which the model and validation notebooks read.
4. Then run `w05`, `w06` and `w07`. Cells that upload results to GitHub are optional.

Built on the FlyRank ML internship template.

**Full paper:** https://ahmedabdelshaheed.github.io/flyrank_machinelearning/
