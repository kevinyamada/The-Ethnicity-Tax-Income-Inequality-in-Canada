The Ethnicity Tax: Income Inequality in Canada (Tableau Dashboard)
https://public.tableau.com/app/profile/kevin.yamada/viz/TheEthnicityTaxHowmuchdoesitcosttobeaminorityinCanada_17681570740750/TheCostofEthnicity

Goal: Quantify and visualize income disparities between majority and minority populations in Canada, and examine how education, geography, and ethnicity interact with real income outcomes.

Tools: Tableau, R, Excel
Methods: Data cleaning, weighted aggregation, exploratory data analysis, interactive dashboard design, descriptive decomposition

1) Problem / Research Question

Canada is often framed as an economically inclusive society, yet income disparities persist across ethnic and minority groups. These gaps are frequently discussed in abstract terms, making it difficult to understand their magnitude, structure, and persistence.

This project asks:

Does it “cost” to be a minority in Canada, and how do income gaps vary by ethnicity, education level, and province?

2) Dataset

Source: Canadian Census Public Use Microdata Files (PUMF)

Census years: 1986, 1991, 1996, 2001, 2006, 2016, 2021

Unit of analysis: Individual-level microdata

Income measure: Real total income (before taxes, CAD)

Key dimensions:

Minority status (majority vs. visible minority)

Ethnic group

Highest education level

Province

All estimates are weighted using Census survey weights

Note: All monetary values are inflation-adjusted and reported before applicable taxes.

3) What I Did (Process)
Data Preparation

Cleaned and filtered Census microdata in R and Excel

Applied survey weights to ensure population-representative estimates

Standardized income and education categories across Census years

Computed income gaps relative to majority populations

Analysis & Visualization Strategy

Calculated median and average real income gaps by:

Ethnicity

Education level

Province

Decomposed gaps to examine whether education alone explains income differences

Designed an interactive Tableau dashboard allowing users to:

Filter by province, ethnicity, education level, and minority status

Explore trends over time

Compare absolute and percentage income gaps

4) Final Dashboard

The final Tableau dashboard integrates multiple views into a single narrative:

Hierarchy of income across ethnic groups

Education vs. income gap comparisons showing that higher education does not fully eliminate disparities

Geographic map highlighting provincial variation

Time-series animations showing persistence of gaps across decades

Public link:
https://public.tableau.com/app/profile/kevin.yamada/viz/TheEthnicityTaxHowmuchdoesitcosttobeaminorityinCanada_17681570740750/TheCostofEthnicity

5) Key Results (What I Found)

Income gaps between majority and minority populations persist across all education levels.

Higher education narrows, but does not eliminate, income disparities.

Income penalties vary substantially by ethnic group, indicating a hierarchy rather than a uniform “minority effect.”

Geographic variation suggests local labor market and structural factors play a significant role.

Interpretation:
Education improves income outcomes overall, but it is not sufficient to overcome structural income penalties associated with minority status in Canada.

6) Limitations

Analysis is descriptive and does not establish causal mechanisms.

Aggregation may mask within-group heterogeneity.

Census PUMF data limits the granularity of certain variables (e.g., occupation, firm-level effects).

7) Future Improvements

If extended, this project could:

Incorporate regression or decomposition methods (e.g., Oaxaca–Blinder)

Add gender and immigration status interactions

Integrate labor market variables such as occupation or industry

Expand the dashboard with narrative annotations for policy audiences

8) How to View / Run

View the interactive dashboard via Tableau Public (link above), or

Open the packaged workbook locally:

The Ethnicity Tax_ How much does it cost to be a minority in Canada_.twbx

Supporting materials:

The Cost of Ethnicity.pdf — static summary/report version

9) Outputs

Interactive Tableau dashboard with multi-dimensional filtering

Visual decomposition of income gaps

Clear, policy-relevant narrative supported by data

10) Skills Demonstrated (Recruiter-Friendly)

Working with large-scale Census microdata

Weighted analysis and population-level estimation

Exploratory data analysis and comparative statistics

Interactive dashboard design (Tableau)

Translating complex inequality data into accessible insights
