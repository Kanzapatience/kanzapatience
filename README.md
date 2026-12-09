<p align="center">
  <img src="assets/banner.svg" alt="Patience, Business Intelligence and Data Analyst: SQL, Python, Power BI, PostgreSQL, DAX" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/anita-patience-592740387"><img src="https://img.shields.io/badge/LinkedIn-Connect-2dd4bf?style=for-the-badge&labelColor=0f1a2b&logo=linkedin&logoColor=2dd4bf" alt="LinkedIn"></a>
  <a href="https://github.com/Kanzapatience/Primebank"><img src="https://img.shields.io/badge/Flagship-PrimeBank-f5b041?style=for-the-badge&labelColor=0f1a2b&logo=postgresql&logoColor=f5b041" alt="PrimeBank project"></a>
  <a href="https://github.com/Kanzapatience/marketing-attribution-project"><img src="https://img.shields.io/badge/Latest-Marketing%20Attribution-a78bfa?style=for-the-badge&labelColor=0f1a2b&logo=googleanalytics&logoColor=a78bfa" alt="Marketing attribution project"></a>
  <a href="https://github.com/Kanzapatience?tab=repositories"><img src="https://img.shields.io/badge/Projects-Browse-8fd3a0?style=for-the-badge&labelColor=0f1a2b&logo=github&logoColor=8fd3a0" alt="Repositories"></a>
</p>

<br>

## About me

I'm **Patience**, a **business intelligence and data analyst** who turns raw, messy data into validated warehouses, predictive models and Power BI dashboards that answer real business questions. My focus is **credit risk, fraud, customer and marketing analytics**: finding the few numbers that change a decision, and proving they hold up.

- 🔍 **Currently:** building out my portfolio, with more projects on the way
- 📈 **Latest work:** a marketing attribution and budget model that reconciles Google Ads, Meta Ads and GA4 to show what paid media really earns
- 🏦 **Flagship:** an end-to-end banking analytics platform covering credit risk, fraud and customer segmentation
- 💬 **Ask me about:** SQL data-quality checks, credit scorecards, fraud rules, multi-touch attribution and DAX
- 🤝 **Open to:** business intelligence, data analyst and risk analytics roles

<br>

## Tech stack

<p align="center">
  <img src="assets/stack.svg" alt="Data and SQL: PostgreSQL, SQL, star schema, data quality, DuckDB, BigQuery. Analysis and ML: Python, pandas, scikit-learn, statistics, SciPy, attribution modelling. BI and delivery: Power BI, DAX, Excel, Git, Power Query, client memos." width="100%">
</p>

<br>

## Project highlights

<p align="center">
  <a href="https://github.com/Kanzapatience/Primebank"><img src="assets/primebank.svg" alt="PrimeBank Financial Analytics Platform: credit risk, fraud and customer analytics on 2.5 million rows, from PostgreSQL to Power BI" width="100%"></a>
</p>

<details>
  <summary><b>🗄️ Data engineering &amp; quality</b></summary>
  <br>

  - Built a layered **PostgreSQL** warehouse (raw → clean → star schema) from raw CSVs, rebuilt end to end by **16 re-runnable SQL scripts**.
  - Designed a star schema with **5 dimensions and 6 facts**, including a loan × month snapshot for point-in-time arrears, roll-rate and vintage reporting, **reconciled to the shilling**.
  - Wrote data-quality rules that found **all 7 injected defect types with 100% precision** and accounted for every raw row (clean + duplicates removed + quarantined).
</details>

<details>
  <summary><b>📉 Credit risk</b></summary>
  <br>

  - Analysed a **KES 7.3bn loan book**: one product was **42% of lending but 63% of write-offs**, and 3 branches defaulted **45–70% above** what their product mix explained.
  - Built a leakage-free **logistic-regression default scorecard** (out-of-time **Gini 0.48**). Approving the best 85% of applicants cuts the bad-loan rate from **12.5% to 9.0%**.
  - Used roll-rate analysis to show **30 days past due is the tipping point** for recovery (57% vs 18%) and recommended contact within the first month.
  - Validated the scorecard out of time, checked calibration and **confirmed equal accuracy for women and men**.
</details>

<details>
  <summary><b>🚨 Fraud &amp; financial crime</b></summary>
  <br>

  - Audited the bank's existing alert rules: they caught **only 27% of fraud**, and **42% of reviews were false alarms**.
  - Designed **5 behavioural rules** (account takeover, structuring, rapid-fire transfers) and a prioritised review queue that would catch **68% more fraud with the same team at 97% precision**.
  - Recommended switching off a rule that produced **0 fraud from 532 reviews**, and automating real-time holds for two rules with 100% precision.
</details>

<details>
  <summary><b>👥 Customer analytics</b></summary>
  <br>

  - Segmented **50,000 customers with k-means**: **32% of customers generate 70% of transaction value**, which shaped retention and fraud-control recommendations.
</details>

<details>
  <summary><b>📊 Power BI dashboard</b></summary>
  <br>

  - **5-page** report across executive, credit, fraud, customer and data-quality views.
  - Library of **38 DAX measures**, including semi-additive month-end balances and inactive-relationship date analysis.
  - Custom **colour-blind-safe theme**, synced slicers and page navigation.
</details>

<p align="center"><sub>Built on a synthetic dataset as a personal portfolio project.</sub></p>

<br>

<p align="center">
  <a href="https://github.com/Kanzapatience/marketing-attribution-project"><img src="assets/attribution.svg" alt="Marketing Performance and Attribution: reconciles Google Ads and Meta Ads with 360k real GA4 sessions. Platforms claimed 5.1x ROAS; the store data shows 2.4x. DuckDB, Python and Power BI." width="100%"></a>
</p>

<details>
  <summary><b>🗄️ Data engineering &amp; quality</b></summary>
  <br>

  - Extracted **360,129 real GA4 sessions and 5,357 orders** from BigQuery, and built a seeded generator for matching Google Ads and Meta Ads exports, with every assumption documented.
  - Built a 3-layer **DuckDB** pipeline (staging → intermediate → star schema) with **17 data tests on every build**: duplicate orders, renamed campaigns, messy UTM tags and text-formatted exports all cleaned.
  - Recovered the right campaign for **96.9% of tagged ad clicks** (checked against an answer key), and repaired the source of **23,000 self-referral sessions**.
</details>

<details>
  <summary><b>🔍 Reconciliation &amp; attribution</b></summary>
  <br>

  - Showed the platforms claimed **3,477 orders when paid ads drove about 1,655**: Meta's claimed **4.81x ROAS was really 1.78x**, below break-even.
  - Exposed a YouTube campaign reporting **4.24x ROAS that returned 0.11x**, and a Meta audience with the cheapest clicks in the account that **never paid back its spend**.
  - Compared **5 attribution models**, including a **Markov chain built from 272,787 journeys**. Retargeting fell from **7.8x to 3.6x** once earlier touches got fair credit.
</details>

<details>
  <summary><b>💰 Budget optimisation</b></summary>
  <br>

  - Fitted **spend-response curves** (Poisson regression with a seasonality control) to find each campaign's **marginal ROAS**, the return on the next dollar.
  - Built a capped budget optimiser: a **$40k plan beats the $45k actually spent by about $9.8k in profit**, and the requested extra $5k would have *lost* money.
  - Flagged the client's own budget test as **underpowered and inconclusive** rather than reporting its result, and designed a 4–6 week regional holdout test to replace it.
</details>

<details>
  <summary><b>📊 Power BI &amp; client delivery</b></summary>
  <br>

  - **5-page** report with **~70 DAX measures**, an attribution-model selector and a **what-if budget simulator** with realistic spend ceilings *(report build in progress)*.
  - A two-page **client memo** in plain language with five actions, each with a dollar impact, plus a portfolio case study.
</details>

<p align="center"><sub>Real GA4 data (Google's public sample) with simulated ad-platform data, fully documented. More projects coming soon.</sub></p>

<br>

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Kanzapatience&show_icons=true&hide_border=true&bg_color=0f1a2b&title_color=2dd4bf&text_color=9fb3c8&icon_color=f5b041&rank_icon=github" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kanzapatience&layout=compact&hide_border=true&bg_color=0f1a2b&title_color=2dd4bf&text_color=9fb3c8" alt="Top languages">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Kanzapatience&hide_border=true&background=0f1a2b&ring=2dd4bf&fire=f5b041&currStreakLabel=2dd4bf&sideLabels=9fb3c8&currStreakNum=e6edf3&sideNums=e6edf3&dates=7d93ab&stroke=24324a" alt="Contribution streak">
</p>

<br>

<p align="center">
  <sub>Thanks for stopping by. Let's find the story in the data. 📊</sub>
</p>
