# TaxCheck (AI 301, Team 9)

TaxCheck checks the math on Form 1040 lines and answers federal tax questions using the IRS's 2025 instructions. Every answer quotes the IRS text and page it came from.

- **Track:** 1, Search and RAG
- **Course:** AI 301, Fall 2026, University of Tennessee, Knoxville
- **Team 9:** Omeed Shirani (Data and Test Set Lead), Cole Durden (Retrieval Lead), Arthur Myers (Generation Lead)

> TaxCheck is a class project, not tax advice.

## How to run

1. Open `TaxCheck_Team9_v3.ipynb` in Google Colab.
2. Go to **Runtime > Change runtime type** and pick **T4 GPU**.
3. Click **Runtime > Run all**, which runs the notebook top to bottom.
   - The first cell installs the libraries.
   - Section 1 downloads the IRS PDFs.
   - No API keys are needed.
4. Section 15 opens the Gradio demo. Section 16 saves all answers and scores to `taxcheck_outputs.zip`.

The first run takes a while because it downloads and compares three answer models.

## Package versions

Tested in Google Colab with a T4 GPU:

```
[paste the output of the version cell here]
```

## Data

- IRS, 2025 Instructions for Form 1040 and 1040-SR: https://www.irs.gov/pub/irs-pdf/i1040gi.pdf
- IRS, Publication 17 (2025), *Your Federal Income Tax*: https://www.irs.gov/pub/irs-pdf/p17.pdf

Both are U.S. government works in the public domain, and the notebook downloads them automatically. The test returns are made up and contain no personal data.

## Where things are in the notebook

| Notebook section | What it does | Who built it |
|---|---|---|
| 1 | Settings and IRS PDF download | Omeed |
| 2–4 | Reading the PDFs and splitting them by section (fonts and bookmarks), plus a passage spot-check | Cole |
| 5 | Search indexes: gte-small + FAISS, BM25, and the reranker | Cole |
| 6 | Python 1040 math check | Arthur |
| 7–8 | **Test set:** 20 items with answer keys, and the IRS passage that answers each one | Omeed |
| 9 | Retrieval scores (BM25 baseline vs. our search) | Cole and Omeed |
| 10 | Answer step: Qwen3-1.7B prompt, citations and answer checks | Arthur |
| 11 | Model comparison and the no-IRS-text baseline | Arthur and Omeed |
| 12 | **Design choice:** splitting by section vs. 300- and 600-word chunks | Cole |
| 12b | 8 newer check questions | Omeed |
| 13–14 | Results table, figure and failure examples | Omeed |
| 15–16 | Gradio demo and saved outputs | Team |

## Results (our run)

| Measure | Baseline | TaxCheck |
|---|---|---|
| Right IRS passage in top 5 (18 items) | BM25: 14 of 18 (78%) | 18 of 18
