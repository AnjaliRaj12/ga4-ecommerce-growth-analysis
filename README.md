<div align="center">

![GA4 E-commerce Analytics](images/banner.png)

# 🛒 GA4 E-commerce Funnel & Retention Analysis

### *Where do shoppers drop off, and what should we fix first?*

4.3M raw events → funnel, retention, attribution and RFM analysis → **3 ranked, testable product recommendations**

<br>

[![Live Dashboard](https://img.shields.io/badge/🚀_Live_Dashboard-Open_now-e4572e?style=for-the-badge)](https://ga4-growth-insights.netlify.app/)

![SQL](https://img.shields.io/badge/SQL-DuckDB-0f766e?style=flat-square&logo=duckdb&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-CSS_·_JS-e4572e?style=flat-square&logo=html5&logoColor=white)
![Netlify](https://img.shields.io/badge/Hosted-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

[Snapshot](#-snapshot) · [Dataset](#%EF%B8%8F-dataset) · [Insights](#-key-insights) · [Recommendations](#-recommendations) · [Dashboard](#-dashboard) · [How It Works](#%EF%B8%8F-how-it-works) · [Setup](#-getting-started)

</div>

![](images/divider.png)

## 📌 Snapshot

Google Merchandise Store, public GA4 sample, **Nov 2020 to Jan 2021** (92 days).

<div align="center">

| 📦 Events | 👥 Users | 🖱️ Sessions | 🧾 Orders | 💰 Revenue | 🎯 Session CVR |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **4.3M** | **270K** | **360K** | **4,451** | **$308K** | **1.35%** |

</div>

> [!IMPORTANT]
> **Fix first: checkout → payment.** Estimated **+$27.3K** in 92 days, *if* the target is reached.

![](images/divider.png)

## 🗂️ Dataset

The data file is **not included in this repository** because it is too large (~1.8 GB; GitHub blocks files over 100 MB). You can view or download it here:

| | Link |
|---|---|
| 👀 **View the data** | [Hugging Face dataset page](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data) |
| ⬇️ **Direct download (CSV)** | [full_flatten_data.csv](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data/resolve/main/full_flatten_data.csv) |
| 📖 **Original source** | [Google's GA4 e-commerce sample for BigQuery](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset) |

After downloading, rename the file to `ga4_flat.csv` and place it in the `data/` folder:

```
data/ga4_flat.csv
```

![](images/divider.png)

## 🔍 Key Insights

| | Question | Finding |
|:---:|---|---|
| 🚪 | **Where do users drop off?** | **77%** of visitors never view a product. **41%** of users who start checkout never reach payment info. |
| 📱 | **Is checkout a mobile problem?** | **No.** Desktop 60.8% · Mobile 62.1% · Tablet 63.3% (checkout → payment). |
| 🔁 | **Who comes back?** | Referral users return best in weeks 1–4 (**8.0%**). Week-1 retention: November **6.0%** vs December **2.8%**. |
| 📣 | **Which channel drives revenue?** | Depends on the model. *Referral* gets **4×** more under last-touch, while *organic* loses over half its credit. |
| 💎 | **Where is revenue concentrated?** | Repeat buyers are **12%** of purchasers but **25%** of revenue. *Lapsed Big Spenders* are the top RFM segment (**30%**). |
| 🔎 | **Does search matter?** | Search sessions convert **3.4×** better (4.1% vs 1.2%). *Correlation, not proof of cause.* |

![](images/divider.png)

## 🎯 Recommendations

Ranked by estimated incremental revenue over 92 days, **if each target is achieved**.

| Priority | Recommendation | Target | Estimated impact |
|:---:|---|---|---:|
| 🥇 | **Guest checkout + express pay** on the first checkout form | Checkout → payment (sessions)<br>61.4% → 66.4% | **+$27.3K**<br>+395 orders |
| 🥈 | **Search bar + best-sellers row** on category landing pages | Category CVR<br>0.87% → 1.08% | **+$15.8K**<br>+228 orders |
| 🥉 | **Day-7 "complete the set" email** to one-time buyers | Repeat rate<br>11.9% → 14.9% | **+$6.8K**<br>+98 orders |

<details>
<summary><b>🧪 View A/B test designs</b></summary>
<br>

| Test | Randomization | Primary metric | Sample per arm | Enrollment |
|---|---|---|---:|---:|
| Checkout | Session, at `begin_checkout` | Checkout → payment (MDE +3 pp) | 4,068 sessions | ~68 days |
| Category landing | User, on category landing | Session conversion | 33,462 sessions | ~58 days |
| Post-purchase email | New one-time buyers, 50/50 holdout | 60-day repeat rate | 2,015 buyers | ~114 days |

*Two-proportion z-test, α = 0.05, power = 0.80. Durations use this sample's traffic.*

</details>

![](images/divider.png)

## 📊 Dashboard

<div align="center">

[![Open the live dashboard](images/live-dashboard.png)](https://ga4-growth-insights.netlify.app/)

*Click the preview to explore the live dashboard*

</div>

### Conversion Funnel

![Conversion Funnel](images/funnel.png)

<table>
  <tr>
    <th width="50%">Conversion by Landing Page</th>
    <th width="50%">Checkout Steps by Device</th>
  </tr>
  <tr>
    <td><img src="images/landing-page.png" alt="Conversion by landing page"></td>
    <td><img src="images/device.png" alt="Checkout steps by device"></td>
  </tr>
  <tr>
    <th>Weekly Cohort Retention</th>
    <th>Who Retains Best?</th>
  </tr>
  <tr>
    <td><img src="images/retention.png" alt="Weekly cohort retention"></td>
    <td><img src="images/retention-channel.png" alt="Retention by channel"></td>
  </tr>
  <tr>
    <th>First-touch vs Last-touch Revenue</th>
    <th>RFM Segments</th>
  </tr>
  <tr>
    <td><img src="images/attribution.png" alt="First-touch vs last-touch revenue"></td>
    <td><img src="images/rfm.png" alt="RFM segments"></td>
  </tr>
</table>

![](images/divider.png)

## ⚙️ How It Works

```mermaid
flowchart LR
    A[GA4 events<br/>flattened CSV] --> B[DuckDB<br/>typed table]
    B --> C[SQL analysis<br/>funnel · retention<br/>attribution · RFM]
    C --> D[export.py<br/>JSON + sample sizes]
    D --> E[Static HTML<br/>dashboard]
    E --> F[Netlify]
    style A fill:#6d28d9,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#0f766e,color:#fff
    style D fill:#d97706,color:#fff
    style E fill:#e4572e,color:#fff
    style F fill:#db2777,color:#fff
```

**SQL techniques:** CTEs · window functions (`LAG`, `FIRST_VALUE`, `ROW_NUMBER`, `NTILE`) · cohort analysis · `FILTER` aggregations · `UNPIVOT` · first-touch vs last-touch attribution

<details>
<summary><b>📂 View project structure</b></summary>

```
.
├── dashboard/
│   ├── data.json              # Exported analysis results
│   ├── index.html             # Built dashboard
│   └── template.html          # Dashboard source
├── data/                      # Local only, not committed
│   ├── ga4_flat.csv           # Raw dataset
│   └── ga4.duckdb             # Generated database
├── images/                    # README screenshots
├── sql/
│   ├── 00_load.sql            # Load and type events
│   ├── 01_funnel.sql          # Funnel, device and landing-page analysis
│   ├── 02_retention.sql       # Cohort retention
│   ├── 03_attribution.sql     # First-touch vs last-touch
│   ├── 04_rfm.sql             # RFM segmentation
│   └── 05_opportunities.sql   # Impact sizing
├── export.py                  # Exports results, builds dashboard
├── run.py                     # Runs the SQL pipeline
├── requirements.txt
└── README.md
```

</details>

![](images/divider.png)

## 🚀 Getting Started

**Just want the results?** Open the [live dashboard](https://ga4-growth-insights.netlify.app/).

**To reproduce the analysis:**

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ga4-funnel-analysis.git
cd ga4-funnel-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset (~1.8 GB, not stored in this repo)
mkdir -p data
curl -L -o data/ga4_flat.csv \
  https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data/resolve/main/full_flatten_data.csv

# 4. Run the SQL, then build the dashboard
python run.py
python export.py
```

**Data source:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce`, used here through a [flattened CSV export](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data).

![](images/divider.png)

## ⚠️ Assumptions & Limitations

- **Open funnel:** 34% of purchasers have no `add_to_cart` event, so the funnel counts whether a step was reached, not strict event order.
- **Merged step:** `begin_checkout` and `add_shipping_info` fire almost identically, so they are treated as one step.
- **Anonymized data:** Obfuscated values such as `(data deleted)` come from Google. `(data deleted)` is left out of the channel charts.
- **Impact figures are scenarios,** not measured results. Each needs its A/B test. The checkout sizing assumes a +5 pp lift, while the test is powered to detect +3 pp.
- **Email timing needs validation:** the median gap between first and second order is 0 days, so many repeat purchases happen before a day-7 email would be sent.

![](images/divider.png)

## 🙏 Acknowledgements

- Built on the original GA4 funnel analysis project by **eloisehe**, with dashboard changes and deployment by Anjali Raj.
- Dataset: Google's GA4 obfuscated e-commerce sample, flattened by [gizdevans](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data).

![](images/divider.png)

<div align="center">

## 👩‍💻 Author

**Anjali Raj**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/anjali-raj-7836a92a3/)
[![Dashboard](https://img.shields.io/badge/Live_Dashboard-View-00C7B7?style=for-the-badge)](https://ga4-growth-insights.netlify.app/)

⭐ *If you found this useful, consider giving the repo a star!*

</div>
