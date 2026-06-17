# LLM-Powered Due Diligence Analyzer

An AI-driven pipeline for adverse media screening and corporate risk classification, using GPT-4.1-mini and live news retrieval.

Built as a portfolio project demonstrating applied LLM engineering in a compliance and due diligence context.

---

## What it does

Given a company name, the pipeline:

1. **Fetches live news** about the company via the GNews API
2. **Classifies each article** using GPT-4.1-mini — determining whether it describes a negative corporate risk event
3. **Filters out non-risk articles** automatically (product launches, financial results, etc.)
4. **Extracts structured 5W1H** elements and risk metadata for each adverse article
5. **Scores risk severity** using a composite category + severity model
6. **Exports results** to an Excel report

---

## Example Output

**Input:** `screen_company("Bayer AG")`

**Output (filtered adverse media only):**

| Company | Risk Category | Severity | Score | Level | Source | Title |
|---|---|---|---|---|---|---|
| Bayer AG | lawsuit | high | 8 | HIGH RISK | Bloomberg | Bayer's $7.25 Billion Bid to Settle Roundup Cases Faces Pushback |

---

## How it compares to `corporate_risk_analyzer`

This project is the LLM-powered companion to [`corporate_risk_analyzer`](https://github.com/MartinBielke/corporate-risk-analyzer):

| Feature | `corporate_risk_analyzer` | `llm_due_diligence_analyzer` |
|---|---|---|
| Classification | Keyword matching | LLM reasoning |
| Input | Manual text | Live news API |
| Explainability | High (keyword trace) | Medium (LLM summary) |
| Cost | Free | API usage cost |
| Languages | English | English (multilingual extensible) |

Both approaches have their place: the rule-based version is fast, free, and fully auditable; the LLM version handles nuanced language and real-time data.

---

## Structure

```
llm_due_diligence_analyzer/
│
├── llm_due_diligence_analyzer.ipynb   # Main notebook
└── README.md
```

---

## Requirements

```
openai
requests
pandas
openpyxl
```

Install with:
```bash
pip install openai requests pandas openpyxl
```

You will need:
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A [GNews API key](https://gnews.io/)

Replace the placeholder values in Cell 1 of the notebook.

---

## Limitations

- GNews free tier returns title + description only (not full article text)
- English-only; multilingual extension planned (German, Spanish prompts)
- No cross-article deduplication — the same event may appear from multiple sources
- LLM outputs are non-deterministic; results may vary across runs

---

## Author

Martin Bielke — [github.com/MartinBielke](https://github.com/MartinBielke)
