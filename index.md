---
title: "Tan Min Fai Micky | Data Science Portfolio"
---

# Tan Min Fai Micky | Data Science Portfolio

I'm a master's student in Data Science specializing in Artificial Intelligence Applications. I'm interested in machine learning, data visualization, and predictive analytics.

<nav aria-label="Projects" class="d-flex flex-wrap border-bottom pb-2 mb-3">
  <a class="mr-3 py-1" href="#featured-project-bike-sharing-demand-analysis">Bike Sharing</a>
  <a class="mr-3 py-1" href="#additional-project-macau-law--gazette-rag">Macau Law &amp; Gazette RAG</a>
  <a class="py-1" href="#additional-project-less-context-better-answers">NLP Context Compression</a>
</nav>

## Featured project: Bike Sharing Demand Analysis

**7,286 rentals per day** in September 2012, the highest monthly average in the two-year dataset. January 2011 had the lowest, at **1,232 rentals per day**.

### Monthly average daily rentals

![Average daily bike rentals by month](images/monthly_rentals.png)

*Each point shows the mean number of rentals per day in that month. Demand rises through spring and summer and falls toward winter.*

### Research question

How do season, weather conditions, and temperature relate to daily bike-sharing demand?

### Approach

I use daily Capital Bikeshare records from Washington, D.C. for 2011–2012. I group rentals by month and weather, then compare normalized feeling temperature with daily rentals. The project uses Python, pandas, NumPy, Matplotlib, and seaborn.

### Feeling temperature and daily rentals

![Feeling temperature and daily rentals](images/temperature_vs_rentals.png)

*Feeling temperature is on the dataset's normalized 0–1 scale. Each point is one day. The positive association does not show that temperature caused higher demand.*

Normalized feeling temperature and daily rentals had a positive Pearson correlation of **0.63**. Clear or partly cloudy days had more rentals on average than light rain or snow days. The README and notebook contain the analysis methods and steps to reproduce it.

- **Project repository:** [Bike Sharing Demand Analysis](https://github.com/TAN-MIN-FAI-MICKY/data-science-project/tree/main/projects/bike-sharing-demand-analysis)
- **Project status:** Analysis, figures, and reproducibility checks are complete. The repository now groups this analysis under `projects/bike-sharing-demand-analysis/`. A classmate reviewed the portfolio, and the feedback-based status update has been published.
- **Limitation:** This observational dataset covers one bike-sharing system and two years. Weather, calendar effects, and other factors vary together, so the results do not establish causation or generalize automatically to other locations.

## Additional project: Macau Law & Gazette RAG

### Research question

Among the legal snapshots registered in the project's corpus manifest, how many are eligible for article retrieval, and how many article-version records and chains are recorded?

### Method and findings

The analysis reads aggregate counts from the published corpus manifest and its linked article-version package. The manifest for corpus `sha256-d108e2d42e314aed`, generated on 2026-11-22, records 792 source snapshots: 681 retrieval-eligible documents and 111 metadata-only records. The linked version package records 200 article-version records across 186 article chains.

![Retrieval eligibility among registered Macau-law snapshots: 681 of 792 documents are retrieval-eligible, and 111 are metadata-only.](https://raw.githubusercontent.com/TAN-MIN-FAI-MICKY/data-science-project/main/projects/macau-law-rag/assets/visualizations/01-retrieval-eligibility.png)

*Snapshot counts by retrieval eligibility. Unit: documents.*

![Article-version evidence: 200 version records across 186 article chains.](https://raw.githubusercontent.com/TAN-MIN-FAI-MICKY/data-science-project/main/projects/macau-law-rag/assets/visualizations/02-version-evidence-counts.png)

*Version records and article chains. Units: records and chains.*

These counts describe the project's registered corpus only. They do not measure coverage of all Macau law, confirm legal effect, or establish the accuracy of generated legal answers.

### Data source and responsible sharing

The project source registry links to official Macau Legal Affairs Bureau and Gazette pages. This repository includes source URLs and aggregate counts, not raw downloads or full legal-text files. Permission to redistribute every registered full text has not been verified.

- **Project files:** [Macau Law & Gazette RAG](https://github.com/TAN-MIN-FAI-MICKY/data-science-project/tree/main/projects/macau-law-rag)
- **Project README:** [Research question, methods, data source, and reproducibility](https://github.com/TAN-MIN-FAI-MICKY/data-science-project/blob/main/projects/macau-law-rag/README.md)
- **Project status:** Local prototype. The 60-case formal evaluation set is still draft, with zero approved cases and zero formal runs. No formal answer-accuracy score is available.
- **Limitation:** These counts come from one dated manifest and a partial corpus. Retrieval eligibility does not establish completeness, current validity, or correctness.

## Additional project: Less Context, Better Answers?

*Evaluating Query-Aware Context Compression for Small Language Models (CISC7021, Group 50).*

### Research question

Can a small language model answer questions just as well when it receives less supporting text?

### Approach and findings

We used BM25 (keyword-based ranking) to select passages, sentences, or sentences with their neighbors. We compared three evidence budgets against full context using Qwen2.5-3B-Instruct on 300 held-out questions from the Natural Questions-based Lost in the Middle benchmark.

Full context achieved **49.39% token F1**, compared with **45.70%** for passage selection at a 1,024-token budget and **38.50%** at a 256-token budget. At 256 tokens, passage selection reduced the average evidence length by **86.84%**, but answers had less overlap with the references. Token F1 measures that overlap; higher is better.

![Answer quality versus average evidence tokens](images/nlp-context-compression/quality_vs_evidence.png)

*Token F1 versus mean evidence length for the three compression methods.*

![Exact match and token F1 by selection method and budget](images/nlp-context-compression/heldout_answer_quality.png)

*Answer quality across the same 300 held-out questions.*

- **Project repository:** [NLP context compression results and methodology](https://github.com/TAN-MIN-FAI-MICKY/data-science-project/tree/main/projects/nlp-context-compression).
- **Status:** Completed group experiment; the portfolio shares aggregate results. The experiment was not rerun for this update.
- **Limitation:** One benchmark, one prompt, and one model family. The experiment does not establish equivalence with full context.

## What I plan to improve

Next, I plan to compare weekday and hourly patterns and test whether a carefully evaluated model can predict rental demand. I will continue improving reproducibility and communication based on future project reviews.

## Technical skills

- **Programming:** Python
- **Data analysis:** pandas, NumPy, data cleaning, exploratory data analysis
- **Visualization:** Matplotlib, seaborn
- **Workflow:** Jupyter Notebook, Git, GitHub, Markdown

## Profile

- GitHub: [TAN-MIN-FAI-MICKY](https://github.com/TAN-MIN-FAI-MICKY)
