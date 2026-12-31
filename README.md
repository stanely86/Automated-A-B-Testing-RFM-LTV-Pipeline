# Automated A/B Testing & RFM/LTV Pipeline

An end-to-end automated analytics pipeline built with **Docker**, **PostgreSQL**, **n8n**, **Gemini**, **Slack**, **Google Docs/Sheets**, and **Looker Studio**. It automates A/B experiment readouts, RFM customer segmentation, 12-month LTV forecasting, anomaly alerting, and executive reporting.

---

## System Architecture

![System Architecture](System%20Architecture.png)

### Pipeline Flow
1. **Data Extraction (`PostgreSQL`)**: Runs two SQL queries (`Query_AB_Metrics` and `Query_RFM_Data`) against the local `growth_db` database to pull experiment assignments and buyer-level transaction history.
2. **Statistical Analysis (`n8n Code Node - JavaScript`)**: Calculates a two-proportion Z-test (conversion rates, absolute lift, 95% CI, z-score, p-value), scores buyers on RFM, projects 12-month LTV, and evaluates an anomaly detection rule.
3. **Anomaly Alerting (`Slack`)**: Routes through the `Anomaly Detected?` branch—when triggered, posts an automated alert to Slack.
4. **Executive Reporting (`Gemini 2.5 Flash` → `Google Docs`)**: Summarizes experiment results, cohort LTV performance, and top VIP leads into a structured 3-section report. A `Strip Markdown for Docs` Code node cleans Markdown syntax before appending cleanly to Google Docs.
5. **BI Sync (`Google Sheets` → `Looker Studio`)**: `Compute RFM & LTV Scores` deduplicates buyers by `user_id` and syncs scored records to Google Sheets, feeding the live Looker Studio dashboard.

---

## Dashboard Preview

![Cohort LTV & RFM Lead Dashboard](Dashboard%20Preview.png)

*View the **[Live Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/02a3a8fe-0388-4ac7-9712-b8763c86ed4e)** or download the offline snapshot: [`Cohort_LTV_&_RFM_Lead_Dashboard.pdf`](Cohort_LTV_&_RFM_Lead_Dashboard.pdf).*

### Key Dashboard Highlights
* **Total Buyers:** `149` unique buyers
* **Avg Predicted 12m LTV:** `$303.79`
* **% VIP Leads:** `18.79%` (28 buyers with RFM score ≥ 12)
* **Visuals Included:** Buyer Count & Avg LTV by `lead_tier`, `acquisition_channel` breakdown, VIP Customers table, and `cohort_month` LTV trend (`2026-09` – `2026-12`).

---

## Methodology

### 1. A/B Experiment (`checkout_flow_v2`)
* **Test:** Two-proportion Z-test comparing **Control** (baseline checkout) vs. **Treatment** (new checkout flow).
* **Confidence Interval:** 95% CI using unpooled standard error; significance threshold set at `p < 0.05`.
* **Anomaly Rule:** Flags `anomaly_detected = true` if treatment significantly underperforms control (`p < 0.05` and `diff < 0`) OR overall conversion drops below `8%`.

### 2. RFM Scoring & 12-Month LTV Proxy
Each unique buyer is scored on a **1–5 scale** for Recency (`R`), Frequency (`F`), and Monetary (`M`):
* **RFM Total:** `rScore + fScore + mScore` (max 15)
* **Lead Tiers:**
  * `VIP`: RFM Score ≥ 12
  * `High-Intent`: RFM Score 9–11
  * `Standard`: RFM Score < 9
* **Predicted 12-Month LTV:**
  $$\text{predictedLtv12m} = \text{AOV} \times (\text{freq} \times 4) \times \text{retentionFactor}$$
  *(where `retentionFactor` is `0.65` for recent buyers with `rScore >= 4`, and `0.35` otherwise)*

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Automated A_B Testing & RFM_LTV Pipeline.sanitized.json` | Exported n8n workflow JSON (with credentials stripped) |
| `System Architecture.png` | Screenshot of the full n8n workflow canvas |
| `Dashboard Preview.png` | Preview image of the Looker Studio RFM & LTV dashboard |
| `Cohort_LTV_&_RFM_Lead_Dashboard.pdf` | Exported PDF snapshot of the Looker Studio report |

---

## How to Import & Run

1. **Import Workflow:** Open your local n8n instance → **Import from File** → select `Automated A_B Testing & RFM_LTV Pipeline.sanitized.json`.
2. **Configure Credentials:** Reconnect your own credentials for **PostgreSQL**, **Gemini (Google AI Studio)**, **Slack**, **Google Docs**, and **Google Sheets**.
3. **Set Up Dashboard:** Sync the output Google Sheet to **Looker Studio** and refresh data source fields to populate all RFM and LTV visuals.
