# Topic modelling of analytic philosophy journals, 2018–2026 (R)

Final project for **Data Science Applications**, MSc in Statistical Sciences, University of Bologna, spring 2026.

**Question.** Did the COVID-19 pandemic or the arrival of generative AI shift the thematic focus of analytic philosophy, measured by topic proportions in journal abstracts?

**Data.** Article metadata from CrossRef for four generalist journals: *Mind*, *Synthese*, *Ethics* and *Noûs*. Over 90% of articles before 2018 had no abstract, so the corpus is restricted to 2018–2026 abstracts: **1,164 documents** in three periods (Pre-Pandemic 2018–19, Pandemic 2020–21, GenAI Era 2022–26).

**Method**
- Text cleaning, stemming (`SnowballC`), domain-specific stopwords, sparse-term trimming, document-term matrix (`tm`)
- LDA (`topicmodels`, VEM); number of topics chosen by **10-fold cross-validated perplexity** over K = 2–12 → minimum at **K = 3**
- Topic proportions by period, and a **Kruskal–Wallis test** per topic on document-level proportions

**Result.** A null result: topic proportions stay at about 1/3 in every period (differences ≤ 0.003), and no Kruskal–Wallis test is significant (p = 0.147, 0.471, 0.918). The report discusses why generalist philosophy journals are expected to be stable.

![Mean topic proportions by period](figures/topic_dynamics.png)

*Mean topic proportions by period: about 1/3 for every topic in every period.*

## Data and how to run
`report.Rmd` contains the full analysis and write-up. The raw CrossRef data (`raw_data.rds`) is not included because of its size. Comparable data can be downloaded from the public CrossRef REST API (for example with the `rcrossref` package) by querying the four journals by ISSN. Save it as `raw_data.rds` in the same folder as `report.Rmd` and knit the file; it runs the full analysis, including the 10-fold cross-validation, and regenerates all figures.
