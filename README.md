# PO Line Item Matching

**Order-entry automation for an industrial supplies distributor.**
Customers write purchase-order lines in their own shorthand. This project matches each line to
the right catalogue SKU using text similarity, LLM attribute extraction and a hybrid CatBoost
ranker, and sends a line to automatic processing only when the wrong-match rate stays under 2%.

Calibo AI Academy · Path 3 · Batch 1 · Mini Use Case 03 (NLP + LLMs & Foundation Models)
Author: **D Koteswara Rao**

| | |
| --- | --- |
| Order lines analysed | 250,000 (June to November 2026) |
| Catalogue size | 15,351 SKUs |
| Best matcher | Hybrid CatBoost, 43.66% top-1 and 67.38% top-5 on validation |
| Wrong matches on auto lines | 1.19% on the test holdout (limit 2%) |
| Backlog cleared | 25,000 pending lines predicted and routed |

## Business question

How much of the order-entry workload can be matched automatically to the right catalogue SKU,
with **no more than 2% wrong matches** on the lines handled automatically, and what does that
free up each month?

The distributor handles about 41,700 order lines a month by hand (about 2 minutes per line,
about 1,400 hours a month), ships the wrong item on about 2.2% of lines, and has a backlog of
25,000 unmatched lines.

## Project page

`index.html` is an interactive summary of the whole project. Open it in a browser from the
repository root.

![Overview and business problem](docs/screenshots/01-overview.png)

![The twelve-phase pipeline](docs/screenshots/02-pipeline.png)

![Results: why matching is hard, baseline and LLM comparison](docs/screenshots/03-results-a.png)

![Results: better matcher, auto-match design, backlog and recommendation](docs/screenshots/04-results-b.png)

![Charts from the notebook](docs/screenshots/05-charts.png)

## Architecture

```mermaid
flowchart TD
    subgraph DATA["1 · Data"]
        A1[("Catalogue<br/>15,351 SKUs")]
        A2[("Order lines<br/>250,000")]
        A3[("Customer<br/>cross-reference")]
        A4[("Attribute gold set<br/>1,000 lines")]
    end

    subgraph PREP["2 · Preparation"]
        B1["Label audit and<br/>text cleaning"]
        B2["Chronological split<br/>train / validation / test"]
    end

    subgraph CAND["3 · Candidate generation"]
        C1["TF-IDF<br/>word + character"]
        C2["Sentence embeddings<br/>all-MiniLM-L6-v2"]
        C3["Combined top-5<br/>candidate pool"]
    end

    subgraph LLM["4 · LLM attribute extraction (samples only)"]
        D1["Gemini 3.5 Flash-Lite<br/>hosted, free tier"]
        D2["Qwen 2.5 3B<br/>local, Ollama"]
        D3["Scored on<br/>the gold set"]
    end

    subgraph RANK["5 · Ranking and routing"]
        E1["Feature engineering<br/>scores, ranks, attribute matches"]
        E2["CatBoost ranker"]
        E3["Platt calibration"]
        E4{"Confidence<br/>≥ 0.6449 ?"}
    end

    subgraph OUT["6 · Output"]
        F1["auto"]
        F2["human review"]
        F3[/"Predictions CSV<br/>line_id, predicted_sku, route"/]
    end

    A1 --> B1
    A2 --> B1
    A3 -. "analysed in EDA" .-> B1
    B1 --> B2
    B2 --> C1
    B2 --> C2
    C1 --> C3
    C2 --> C3
    A4 --> D3
    D1 --> D3
    D2 --> D3
    D1 -- "extracted attributes" --> E1
    C3 --> E1
    E1 --> E2 --> E3 --> E4
    E4 -- "yes" --> F1
    E4 -- "no" --> F2
    F1 --> F3
    F2 --> F3
```

The confidence threshold is chosen on validation data only and frozen before the test set is
scored, so the 2% check on the test holdout is a fair one.

## Deliverables

| Deliverable | Location |
| --- | --- |
| Notebook (DBIM canvas at the top, all phases) | `notebooks/MUC03_PO_Line_Matching.ipynb` |
| Predictions for the 25,000 pending lines (`line_id, predicted_sku, route`) | `outputs/predictions/Koteswara Rao_MUC03_Pending_Predictions.csv` |
| Presentation (7 slides) | `presentation/MUC03_PO_Line_Matching_Presentation.pptx` |
| Interactive project page | `index.html` |
| Recommendation | Final section of the notebook and the last slide |

## Approach

The notebook is one end-to-end pipeline in 12 phases.

| Phase | What it does | Brief outcome |
| --- | --- | --- |
| 1 | Load the four CSVs, EDA, label audit, chronological split | – |
| 2 | Text cleaning for catalogue and order-line descriptions | – |
| 3 | Why matching is hard, with evidence | A |
| 4 | TF-IDF baseline matcher | B |
| 5 | Sentence-embedding matcher (`all-MiniLM-L6-v2`) | B |
| 6 | Evaluation on the time-based test set | B |
| 7 | Attribute extraction with a hosted LLM (Gemini) | C |
| 8 | Local small model (Qwen via Ollama) vs Gemini on the gold set | C |
| 9 | Hybrid matcher: TF-IDF + embeddings + attributes, ranked by CatBoost | D |
| 10 | Confidence calibration and auto/human routing against the 2% limit | E |
| 11 | Run the frozen pipeline on the 25,000 pending lines | F |
| 12 | Business impact and recommendation | G |

Saved files use an older phase numbering (`phase4_…` to `phase14_…`), so file prefixes do not
match the notebook phase numbers one to one.

### Time-based holdout

Only matched lines with a valid catalogue SKU are used. The split is chronological:

| Split | Lines | Dates |
| --- | --- | --- |
| Train | 153,939 | 2026-06-01 to 2026-09-23 |
| Validation | 32,563 | 2026-09-24 to 2026-10-18 |
| Test | 33,551 | 2026-10-19 to 2026-11-12 |

## Results

### A. Why matching is hard

| Rank | Cause | Evidence (training data) |
| --- | --- | --- |
| 1 | Identical descriptions linked to more than one SKU | 9,070 lines (5.89%) |
| 2 | Missing catalogue attributes | 2,898 attribute cells (3.15%) |
| 3 | Very short descriptions (2 words or fewer) | 2,864 lines (1.86%) |

Customers also use 4,849 words that never appear in the catalogue.

### B. Text-similarity baseline

| Representation | Validation top-1 | Validation top-5 | Test top-1 | Test top-5 |
| --- | --- | --- | --- | --- |
| TF-IDF | 35.30% | 62.26% | 34.37% | 61.45% |
| Sentence embeddings (`all-MiniLM-L6-v2`) | 20.80% | 38.11% | – | – |

### C. LLM attribute extraction

Both models ran on the same 491 gold-set lines.

| Metric | Qwen 2.5 3B (local, Ollama) | Gemini 3.5 Flash-Lite (hosted, free tier) |
| --- | --- | --- |
| Mean attribute accuracy | 29.43% | 46.23% |
| Invented attributes (stated when gold says NOT STATED) | 6.79% | 6.18% |
| Mean time per line | 3.23 s | 2.19 s |
| Lines completed | 488 | 491 |
| All six attributes correct | 0.00% | 4.68% |
| API cost per 1,000 lines | ₹0 (hardware and electricity excluded) | ₹0 on the free tier (rate-limited) |

Per-attribute accuracy is in `outputs/evaluation/phase10_500_attribute_metrics.csv`.

### D. Improved matcher

Validation set, 32,563 lines:

| Method | Top-1 | Top-5 |
| --- | --- | --- |
| TF-IDF ranking (word + character) | 40.17% | 67.05% |
| Sentence-embedding ranking | 19.22% | 36.94% |
| Hybrid CatBoost | 43.66% | 67.38% |

The hybrid model lifts top-1 by about 3.5 points. The combined candidate pool contains the
correct SKU for 69.39% of lines, which caps what the ranker can achieve.

### E. Auto-match design

CatBoost scores are calibrated with Platt scaling. The threshold (0.6449) was chosen on
validation data only and frozen before the test set was scored.

| Test-set metric | Value |
| --- | --- |
| Lines routed to auto | 2,427 of 33,551 (7.23%) |
| Wrong matches among auto lines | 29 (1.19%) |
| 95% Wilson upper bound | 1.71% |
| 2% limit | Met |

### F. Backlog

| Route | Lines |
| --- | --- |
| auto | 101 |
| human | 24,899 |

All 25,000 pending lines are present, every predicted SKU exists in the catalogue, and the file
has exactly the three required columns.

### G. Monthly impact

From the Phase 12 business impact table in the notebook
(`outputs/evaluation/phase14_business_impact_summary.csv`):

| Metric | Value | Evidence |
| --- | --- | --- |
| Total pending PO lines | 25,000 | Measured |
| Automatically routed lines | 101 | Measured |
| Human-review lines | 24,899 | Measured |
| Automation coverage | 0.4% | Measured |
| Human-review workload | 99.6% | Measured |
| Historical mean manual entry time | 117.62 seconds per line | Measured |
| Estimated hours saved on pending batch | 3.3 hours | Estimated |
| Estimated remaining human workload (pending batch) | 813.53 hours | Estimated |
| Average monthly order volume | 41,666.67 lines | Measured historical average |
| **Estimated monthly hours saved** | **5.5 hours** | Estimated |
| Estimated monthly human workload | 1,355.89 hours | Estimated |
| Estimated monthly Gemini cost | Not available | Actual billing rate or usage data unavailable |

## Models used

| Model | Version | Where it runs | Cost |
| --- | --- | --- | --- |
| TF-IDF | scikit-learn 1.9.1 | Local | ₹0 |
| Sentence Transformer | `sentence-transformers/all-MiniLM-L6-v2` | Local | ₹0 |
| CatBoost ranker | catboost 1.2.10 (1,000 iterations, depth 8, learning rate 0.03) | Local | ₹0 |
| Qwen | `qwen2.5:3b` via Ollama | Local | ₹0 API cost |
| Gemini | `gemini-3.5-flash-lite` via `google-genai` | Hosted, free tier | ₹0, subject to rate limits (HTTP 429 when the quota is used up) |

LLM calls are limited to samples of about 500–1,000 lines. The full 250,000 lines are never
sent to an LLM.

## Known limitations

- Automation coverage is low: 7.23% on the test set and 0.4% on the pending backlog.
- The pending lines have no true labels, so their wrong-match rate is not measured here.
- The customer cross-reference file is analysed in Phase 1 but is not used by the matcher.
- Actual Gemini billing was not measured; cost is reported as free tier only.
- LLM attribute accuracy is low, so extracted attributes are used only as ranking features.

## Project structure

```
Koteswara Rao_MUC03_PO_Line_Matching/
├── data/
│   └── raw/                 # the four source CSVs
├── docs/
│   └── screenshots/         # images used in this README
├── models/
│   └── saved_models/        # final CatBoost model, TF-IDF vectorizers, calibrator, configs
├── notebooks/
│   └── MUC03_PO_Line_Matching.ipynb
├── outputs/
│   ├── evaluation/          # metric tables per phase
│   ├── plots/               # charts
│   └── predictions/         # final predictions file and LLM comparison results
├── presentation/
│   └── MUC03_PO_Line_Matching_Presentation.pptx
├── index.html               # interactive project page
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

Large intermediate files (processed data, embeddings, candidate tables, the downloaded
MiniLM model) are not in the repository. The notebook recreates them under `data/processed/`
and `models/`.

## How to run

Tested with Python 3.11.9 on Windows.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

1. Copy `.env.example` to `.env` and add a Gemini API key.
2. Install [Ollama](https://ollama.com) and pull the local model: `ollama pull qwen2.5:3b`.
3. Open `notebooks/MUC03_PO_Line_Matching.ipynb` and run all cells from top to bottom.

The LLM phases save progress to CSV and resume from it, so a rate-limit stop does not lose
completed work. A full run rebuilds `data/processed/`, the embeddings and all outputs.

## Credits

The background photo in the presentation is "Garage tools collection" by Nenad Stojkovic,
used under CC BY 2.0, via Wikimedia Commons. All data is synthetic and provided by the
Calibo AI Academy for this use case.
