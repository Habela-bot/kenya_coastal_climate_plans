# kenya_coastal_climate_plans
Assessing gender and youth commitments in climate action plans in Kenya coastal counties.
Capstone project for the YSE Environmental Data Science Certificate.
# Project Description
Coastal communities in Kenya depend heavily on climate-sensitive livelihoods such as fishing, tourism and natural resources, and women and youth play key roles in them. Each county sets out its climate priorities in a County Climate Change Action Plan, which guides how the county spends climate finance, including funds under the national Financing Locally Led Climate Action (FLLoCA) program. This project assesses whether the plans of Kenya’s coastal counties describe women and youth only as vulnerable groups, or go beyond that to make concrete commitments to include them as participants and leaders, and where the plans could become more inclusive. 
Research Questions
1.	**How often do county climate plans mention women, gender, and youth?**
2.	**How are women and youth described: as vulnerable groups, beneficiaries, or active participants and leaders?**
3.	**When plans mention women and youth, do they include specific details such as actions, targets, timelines, budgets, or responsible offices?**
4.	**How do these patterns differ across counties?**

Scope: six coastal counties (Mombasa, Kilifi, Kwale, Lamu, Tana River and Taita-Taveta), mainly their County Climate Change Action Plans for 2023–2027.


## Data

| File | Description | Units | Source |
|------|-------------|-------|--------|
| `raw_data/kenya_census_2019_age_sex_county.csv` | Population by age, sex, county and sub-county, all 47 counties | Number of people | Kenya National Bureau of Statistics, 2019 Census, Volume III, Table 2.3, through the rKenyaCensus R package (table `V3_T2.3`) |
| `clean_data/census_2019_coastal_counties_clean.csv` | One row per coastal county: population by sex, women, and youth aged 18–34 | People and percent | Made by `scripts/1_data_clean.ipynb` |
| `clean_data/plan_word_counts.csv` | One row per plan: pages, total words, and mentions of "women", "youth" and "vulnerable" | Counts and mentions per 1,000 words | Made by `scripts/2_read_plans.ipynb` |

### County climate plans
The PDFs are public but not stored in this repository. Download each one and save it in `raw_data/plans/` with the name shown.

| County | Save as | Link |
|--------|---------|------|
| Kilifi | `kilifi_cap.pdf` | [PDF](https://www.maarifa.cog.go.ke/sites/default/files/2024-07/Kilifi%20County%20CC%20Action%20Plan%20%282023-2027%29%20Reviewed%20%281%29.pdf) |
| Kwale | `kwale_cap.pdf` | [PDF](https://www.maarifa.cog.go.ke/sites/default/files/2024-06/Final%20Kwale%20County%20Climate%20Change%20Action%20Plan%202023-2027%20%281%29.pdf) |
| Taita-Taveta | `taita_cap.pdf` | [PDF](https://www.maarifa.cog.go.ke/sites/default/files/2024-07/Taita%20Taveta%20CCCAP%202023-2027%20-REVISED%20VERSION.pdf) |
| Tana River | `tana_cap.pdf` | [PDF](https://www.maarifa.cog.go.ke/sites/default/files/2024-07/Tana%20River%20CCCAP%20Final%20%20OCT%202023.pdf) |
| Mombasa | `mombasa_cap.pdf` | [Download page](https://web.mombasa.go.ke/download/mombasa-county-climate-action-plan-a4-fa/) |

### How the datasets fit together

Both datasets have one row per county. I will join them using county_key in the census table and county in the plans table. Lamu has census data but no climate plan yet, so it is not included in the comparison for now. Joining the two lets me ask whether counties with a larger share of youth mention youth more in their plans, or whether mentions depend more on what each county chooses to prioritize.
## Repository structure

```
kenya_coastal_climate_plans/
├── README.md
├── raw_data/       ← original census file (climate plan PDFs go in raw_data/plans/)
├── clean_data/     ← cleaned census table and plan word counts
├── results/        ← charts
└── scripts/        ← notebooks, numbered in the order they run
```
# How to run the code
The scripts are Google Colab notebooks written in R. Each one connects to Google Drive with one Python cell, then switches to the R runtime.

1. Run `scripts/0_project_setup_.ipynb` to create the project folders in Google Drive.
2. Put the census CSV from this repository in `raw_data/` in Drive.
3. Create a `plans` folder inside `raw_data/`, then download the plans listed above into it, using the file names shown.
4. Run `scripts/1_data_clean.ipynb` to check and clean the census data.
5. Run `scripts/2_read_plans.ipynb` to read the plans and count keywords.
6. Run `scripts/3_explore.ipynb` to make the chart in `results/`.

## Data cleaning steps
**Census**
1. Checked for missing values, repeated rows, and rows where male plus female does not equal the total.
2. Kept the six coastal counties, using whole-county rows only so that no one is counted twice.
3. Counted youth aged 18–34 (the definition in Kenya's constitution) from the single-year age rows.
4. Added percentages of women and youth, and a `county_key` column that matches the plans table.

**Climate plans**
1. Read the text of each PDF with the `pdftools` package.
2. Counted "women", "youth" and "vulnerable" in each plan, ignoring capital letters.
3. Divided by total words to get mentions per 1,000 words, because the plans differ in length.

## Known data issues
1. The national census file has missing values, but none are in the coastal county rows used here.
2. The census total is male plus female. The small number of intersex people counted is not in this table.
3. Lamu's Climate Change Action Plan (2023–2027) was not found online, so five plans are compared.
4. Mombasa's plan covers 2023–2050, while the other four cover 2023–2027.
5. Kwale's plan says 2023–2027 on the cover but 2022–2027 in its page headings.
6. Text inside images is not counted.
7. "Vulnerable" can describe places or systems as well as people.

## Status and next steps
- [x] Clean the census data and add quality checks
- [x] Read five county plans and count keywords
- [x] Make a first chart comparing counties
- [ ] Find Lamu's climate plan
- [ ] Read the sentences that mention women and youth, and label each as vulnerable, beneficiary, or participant/leader
- [ ] Record whether each mention includes an action, target, budget or responsible office

## AI Disclosure
I used AI to learn more about how i need to go about the data issues i experienced and how to read pdfs through R.

write README
