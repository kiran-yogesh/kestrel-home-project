# Kestrel Home — Warranty Claim Review (Variant C)

A local, human-in-the-loop warranty fraud-risk triage service. The model returns a **relative ranking score**, not a calibrated probability and not an automatic fraud decision.

## Quick start (clean machine; no paid API key)

Requirements: Python 3.10–3.12.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000. The screen submits one JSON claim to `POST /predict`. The service uses the included local CatBoost model and reference artifacts; it makes no paid API or network model calls.

Health check: http://127.0.0.1:8000/health

## API

`POST /predict` accepts one claim record:

```json
{
  "claim_id": "DEMO-001",
  "submitted_at": "2026-07-01 10:30:00",
  "partner_id": "SP3207",
  "sku": "KH-AF-03",
  "product_serial": "KH123456789",
  "days_since_purchase": 240,
  "claim_amount_inr": 3200,
  "photo_attached": "Y",
  "partner_inspected": "Y",
  "claim_description": "motor not running",
  "inspector_note": "Motor winding failure confirmed",
  "customer_prior_claims": 1,
  "source": "crm"
}
```

Response includes `risk_score`, up to three positive-contribution reasons, and decision guidance. Higher scores mean higher relative risk. Do not interpret the number as a probability or automatically reject/hold a claim from it.

## Repository contents

- `predictions.csv` — required root submission file, 2,252 rows, exact `claim_id,score` schema.
- `app.py`, `features.py`, `static/index.html` — local FastAPI service and screen.
- `artifacts/fraud_model.cbm` — trained CatBoost model.
- `artifacts/partners.csv`, `artifacts/products.csv` — reference data needed for inference.
- `artifacts/partner_history.csv` — minimal partner-level labelled-history aggregates as of 30 June 2026.
- `artifacts/validation_report.json`, `artifacts/validation_predictions.csv` — out-of-time validation evidence.
- `artifacts/review_queue_top40.csv` — July–September test-set top 40 per month (120 rows; no outcomes inferred).
- `memo-to-ritu.md` — one-page business memo.
- `evidence.md` — validation, costs, failure modes and safeguards.
- `submission-form.md` — completed submission form.
- `screen-recording-script.md` — guide for the required three-minute recording.

## Reproducing training and predictions

The raw data pack is not included in this repository. This is deliberate: the operations policy says customer and operational data must not be published or shared beyond the engagement team. Keep the repository private and restrict access.

To retrain, copy these supplied files into `data/`:
- `train.csv`
- `test_unlabelled.csv`
- `partners.csv`
- `products.csv`
- `sample_submission.csv`

Then run:

```bash
python train_model.py
```

This regenerates the model, validation report, partner-history aggregates and root `predictions.csv`. Do not upload the raw pack or repository to a public repository.

## Data decisions

- Repeated `claim_id` values are collapsed to one claim because the email says partners resubmit bounced claims.
- Undecided CRM outcomes are excluded.
- All `legacy_zoho` rows are excluded from supervised training because the email warns that unresolved legacy cases may have migrated as zero.
- Claim descriptions are treated as untrusted text. The feature pipeline keeps known fault phrases and removes unexpected suffixes, including instruction-like content.
- Validation is chronological: October 2025–April 2026 train; May–June 2026 validation.
- New-partner status is a feature, not a verdict. Unseen partners have a neutral smoothed partner-history prior.

## Evaluation summary

Out-of-time validation: ROC AUC 0.804; PR AUC 0.236; 36 fraud outcomes among 1,422 claims. Under 40 reviews/month, the top 40 caught 4 frauds in May and 14 in June. An always-genuine baseline had 97.47% accuracy, demonstrating why accuracy alone is misleading. See `evidence.md`.

## Safety and limitations

This is a decision-support prototype, not a fraud adjudicator. False positives delay genuine repairs and can incur goodwill. Scores are not calibrated probabilities. Human investigation and independent evidence are required before any adverse action. Review capacity must remain at or below 40 claims per month.

## AI/tool disclosure

ChatGPT was used as a coding and analysis assistant. CatBoost runs locally. No paid model API, paid inference endpoint or external data API is used. Incremental API cost: ₹0.
