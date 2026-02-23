# Transaction Categorization

Research project on classifying personal banking transactions into `Essential`, `Non-Essential`, and `Excluded` categories using a rule-based financial taxonomy and annotated synthetic bank statement data.

---

## Project Summary

This project explores transaction categorization for personal finance analysis. The core objective is to build a structured, explainable classification approach that can be used for:

- spending behavior analysis
- budgeting support tools
- financial data preprocessing for future ML/NLP models

The repository includes raw synthetic statements, categorized outputs, annotation files, and supporting research documents/presentations.

---

## Key Highlights

- `33,868` total synthetic transactions
- `10` customer statement files
- `5,000` annotated transactions (`500` labeled rows per customer file)
- `10` top-level categories and `27` transaction types in the rule taxonomy
- Date coverage: `2023-09-01` to `2025-08-31`

### Annotated Label Distribution (5,000 rows)

| Label | Count | Share |
| --- | ---: | ---: |
| Non-Essential | 4,157 | 83.1% |
| Essential | 707 | 14.1% |
| Excluded | 136 | 2.7% |

---

## Problem Statement

Bank statements contain transaction descriptions that are noisy, inconsistent, and difficult to analyze directly. This project addresses that by defining a rule-based categorization framework that maps transactions into meaningful spending classes for downstream analysis.

---

## Methodology

1. Define a financial taxonomy (`category`, `type`, `classification`, `rule/examples`)
2. Prepare synthetic bank transaction datasets
3. Annotate a representative subset of transactions
4. Categorize transactions into:
   - `Essential`
   - `Non-Essential`
   - `Excluded`
5. Export categorized statements for analysis and validation

---

## Repository Structure

```text
.
├── README.md
├── data
│   ├── annotations
│   │   ├── Test.xlsx
│   │   └── Test_annotated.xlsx
│   ├── processed
│   │   └── categorized_statements
│   ├── raw
│   │   ├── person_statements
│   │   └── test_samples
│   └── reference
│       └── Rule.csv
├── docs
│   ├── presentations
│   └── reports
└── archive
```

### Folder Details

- `data/reference/Rule.csv` - transaction categorization rules and examples
- `data/raw/person_statements/` - synthetic customer transaction statements
- `data/raw/test_samples/` - test/sample transaction files
- `data/processed/categorized_statements/` - categorized outputs
- `data/annotations/` - annotation workbooks used during research
- `docs/presentations/` - project presentation slides
- `docs/reports/` - research report document(s)
- `archive/` - original zip exports/backups (ignored by Git)

---

## Research Notes

- This repository focuses on research artifacts, data organization, and rule-based classification outputs.
- The statement data included here is synthetic (not real personal banking data).
- The labeled subset is intentionally curated and can be used as a starting point for a supervised model later.

---

## Future Work

- Train an ML/NLP classifier on the annotated subset
- Add evaluation metrics (precision, recall, F1-score)
- Build a simple dashboard for category-level spending analysis
- Expand the taxonomy for edge cases (transfers, mixed-purpose merchants, ambiguous descriptions)
