# RAPTOR vs KG²RAG under Limited Context Budgets

Code and results for my COE 549 (Advanced Large Language Models, LAU) final project.

The project compares three ways of choosing evidence for a small reader (Qwen2.5-3B-Instruct) on QuALITY long-story questions:
- **Flat dense retrieval**
- **RAPTOR**, a reimplementation with recursive cluster summaries
- **KG²RAG**, an adapted version with entity-graph expansion and a cross-encoder reranker

All three use the same passages, embedder, packing rule and reader, under evidence budgets of 512, 1,024 and 2,048 tokens. The test set is 10 QuALITY v1.0.1 development articles, with 177 questions and 1,770 answers.

## Main results

Accuracy (%) on all 177 questions, with 95% article-bootstrap intervals:

| Method | 512 | 1,024 | 2,048 |
|---|---|---|---|
| No retrieval | 34.5 [26.7, 42.2] | | |
| Flat dense | 46.3 [41.3, 51.2] | 51.4 [44.9, 57.8] | **55.9** [49.0, 62.4] |
| RAPTOR | 47.5 [39.4, 55.2] | 52.5 [45.7, 58.5] | 53.1 [47.6, 58.0] |
| KG²RAG (adapted) | 47.5 [37.1, 58.1] | 49.7 [40.9, 57.9] | 49.2 [42.8, 55.1] |

At 2,048 tokens, flat retrieval led KG²RAG by 6.8 points [1.7, 12.8]. Building the graph index took about 16 times RAPTOR's build time. All 18 paired comparisons are in `results/final_paired_differences.csv`.

## What is in this repository

| Path | Contents |
|---|---|
| `lara-raptor-kg2rag.ipynb` | The full Kaggle notebook (CELL 1 to CELL 40), with all outputs |
| `results/final_answers.csv` | All 1,770 answers: one row per question, method and budget, with prediction, correctness, evidence tokens and selected units |
| `results/final_accuracy_intervals.csv` | Accuracy with 95% intervals, for all questions and for hard questions |
| `results/final_paired_differences.csv` | All 18 paired differences with 95% intervals |
| `results/final_per_article.csv` | Accuracy for each article |
| `results/final_index_costs.csv`<br>`results/final_latency_summary.csv`<br>`results/final_retrieval_timings.csv` | Build cost and query cost |
| `results/final_verification.json`<br>`results/measurement_notes.json` | Completeness checks and notes on how things were measured |
| `results/error_review_cases.json`<br>`results/error_review_selection.json` | Exported cases for error review |
| `results/figures/` | Charts produced by the notebook |
| `results/export_inventory.json` | SHA-256 hash of every exported file |
| `results/Lara_RAG_executed_session.ipynb` | Code history of the executed session, saved by CELL 40 |
| `configs/` | Frozen protocol and settings, plus the lm-format-enforcer compatibility patch |
| `logs/` | Environment and package list, extraction, graph and RAPTOR build reports |
| `audit/summary_audit_20.md` | Audit of 20 randomly sampled RAPTOR summaries |
| `audit/pilot_audit_63442.json` | Pilot summary audit |
| `requirements.txt` | Package versions used |

## How to reproduce

1. Create a Kaggle notebook. Set the accelerator to **GPU T4 x2** and turn **Internet on**.
2. Import `lara-raptor-kg2rag.ipynb` into it (File > Import Notebook).
3. Run the cells in order. Here is what each group of cells does:
   - **CELL 1** checks the environment.
   - **CELL 2 and 3** load the pinned models:
     - `Qwen/Qwen2.5-3B-Instruct`, revision `aa8e7253`
     - `sentence-transformers/multi-qa-mpnet-base-cos-v1`, revision `d51b22a1`
     - `BAAI/bge-reranker-base`, revision `2cfc18c9`, loaded in CELL 22
   - **CELL 4** downloads QuALITY v1.0.1 (repository revision `f84977c4`).
   - **CELL 5 to 31** are the development pilot on 3 training articles.
   - **CELL 32** freezes the protocol (SHA-256 `3fc8fb2f`) and selects the 10 development articles.
   - **CELL 33 to 36** build the indexes.
   - **CELL 37** answers all questions.
   - **CELL 38 and 39** compute the intervals, cost tables and charts.
   - **CELL 40** saves the exports.
4. The final evaluation takes about 3.4 hours on 2x T4. Graph extraction alone takes about 2.7 hours.

Two other kinds of cells are in the notebook:
- The **RESUME** cells were used to continue after a Kaggle session reset.
- **REPAIR 17E** pins `packaging==26.3` and patches one import line in lm-format-enforcer 0.11.3 so that it works with Transformers 5.20.2.

Read the comment at the top of these cells before running them.

Results are written to `/kaggle/working/lara_rag_final/exports/`.
