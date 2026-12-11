# Exploratory Data Analysis project

## Team

| Name      | Branch  |
| --------- | ------- |
| **Karla Olivares** | `karla` |
| **Liam Bitterroff**  | `liam`  |

Team repository: [limabit-71/ds-eda-project-template](https://github.com/limabit-71/ds-eda-project-template)

Tools used: Python, pandas, SQL and data visualisation.

# Finding Nicole a Lively, Central Home in Seattle downtown

Exploratory data analysis of **21,597 home sales** in King County (Seattle area, USA) between May 2014 and May 2015.

---

## 1. The Client and Her Questions

|            |                                                                                           |
| ---------- | ----------------------------------------------------------------------------------------- |
| **Client** | Nicole Johnson (buyer)                                                                    |
| **Wants**  | A lively, central neighbourhood within middle price range and looks to buy with the right timing (within one year) |

Her needs translate into three business questions:

1. **Where?** Which central areas are lively?
2. **How much?** What is a "middle" price, and what can she get for it close to downtown?
3. **When?** Is there a cheaper time of year to buy?

---

## 2. Our EDA Process

| Step | What we did                                                          | Where                                    |
| ---- | -------------------------------------------------------------------- | ---------------------------------------- |
| 1    | **Understand the goal:** translated Nicole's wishes into 3 questions | Given case in class.                     |
| 2    | **Get the data:** joined 2 tables using SQL in Dbeaver.              | `03_fetching_the_data_eda.ipynb`         |
| 3    | **Explore:** understood the data identified any red flags.           | `04_eda.ipynb`                           |
| 4    | **Form hypotheses:** wrote what we expected before testing           | `04_eda.ipynb` · this README (section 5) |
| 5    | **Clean:** chose data to work with and prepared it for analysi       | `04_eda.ipynb`                           |
| 6    | **Analyse:** tested each hypothesis with numbers and charts          | `04_eda.ipynb`                           |
| 7    | **Share:** insights and recommendations for Nicole                   | This README  and Slides                 |

---

## 3. The Data

|                     |                                                  |
| ------------------- | ------------------------------------------------ |
| **Source**          | King County House Sales ([Kaggle][kaggle])       |
| **Database**        | PostgreSQL, `eda` schema (explored in DBeaver)   |
| **Tables**          | `king_county_house_details`                      |
|                     | `king_county_house_sales` (joined in SQL)        |
| **Size**            | 21,597 sales × 21 columns                        |
| **Period**          | 2 May 2014 – 27 May 2015                         |
| **Column meanings** | See [`column_names.md`](column_names.md)         |

[kaggle]: https://www.kaggle.com/datasets/harlfoxem/housesalesprediction

---


### Cleaning decisions

**No sales were removed.** We only fixed the values Nicole's analysis needs:

- Dates converted from text to dates; the two long column names shortened to `date` and `price`.
- `yr_renovated`: missing values set to 0, and years typed with an extra digit cut back to 4 digits (e.g. 19910 → 1991).
- `sqft_basement`: missing values set to 0, then rebuilt as `sqft_living − sqft_above` where possible.
- `waterfront` and `view` left as they are: they don't matter for Nicole.
- One house with **33 bedrooms** (probably a typo) flagged but kept: bedrooms are not one of Nicole's drivers.
- **Outliers kept on purpose.** Expensive homes are real sales. We *filter* to Nicole's budget instead of deleting them.
- 12 homes sold before the year they were built: potential real pre-construction sales, kept.

---

## 4. Assumptions

The client is fictional, so we defined her wishes in measurable terms:

| Nicole's wish          | How we measured it                                                                                                   |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Central**            | Straight-line distance to downtown Seattle (47.6062, −122.3321). We searched online to confirm this.                 |
| **Lively**             | Dense neighbourhoods: large homes on small lots → `urban_intensity` = `sqft_living15` ÷ `sqft_lot15`                 |
| **Middle price range** | Budget **$250,000 – $650,000** (the middle 50% of prices runs from $322,000 to $645,000); the budget cannot increase |
| **Busy / quiet month** | Number of sales per month above / below the average (1,746)                                                          |
| **Right timing**       | Within one year; we assume next year's market behaves like the year in the data                                      |

We also assume Nicole is willing to accept a smaller home to get the right price and location.

---

## 5. Hypotheses We Tested

We wrote each hypothesis **before** analysing the data, then checked it against the numbers.

| #   | Hypothesis                                                                                                                                           |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Location:** A central location is required, but the closer to downtown, the higher the price. If no houses are available, widen the search radius. |
| 2   | **Lively:** The smaller the neighbouring land lots, the more crowded or lively the area.                                                             |
| 3   | **Timing:** With a flexible one-year window, buying when the market is less busy can be cheaper.                                                     |

Questions we asked ourselves for each hypothesis:

| #   | Hypothesis | Questions                                                                     |
| --- | ---------- | ----------------------------------------------------------------------------- |
| 1   | Location   | Is there enough data about the city centre, compared to other neighbourhoods? |
|     |            | Can we tell from the data what distance is adequate for the size of Seattle?  |
|     |            | Can we tell anything about neighbourhood density from the data?               |
|     |            | The closer to downtown, the smaller the house the client can afford?          |
| 2   | Lively     | Does the data include a diverse range of house sizes per area?                |
|     |            | Are there other values we can use to measure density or crowdedness?          |
| 3   | Timing     | Is there a correlation between the number of sales and prices per month?      |
|     |            | Does the data hold enough information to compare months within 1 year?        |
|     |            | Does the data include a diverse or a homogeneous range of house prices?       |
|     |            | Is there a difference in price depending on the month of purchase?            |

Data used for each hypothesis:

| Hypothesis | Data used                                                                             |
| ---------- | ------------------------------------------------------------------------------------- |
| Location   | `lat`, `long` → distance to downtown, `price`, `sqft_living` → price per sq ft        |
| Lively     | `sqft_living15`, `sqft_lot15` → `urban_intensity`, `zipcode`, `price`, `yr_renovated` |
| Timing     | `date` → `year_month`, sales per month, median `price`, price per sq ft               |

---

## 6. Hypothesis Results

| #   | Hypothesis | Result           | Key evidence                                                    |
| --- | ---------- | ---------------- | --------------------------------------------------------------- |
| 1   | Location   | Supported        | Price and price per sq ft fall with distance to downtown        |
|     |            |                  | Steepest drop at 10–15 miles                                    |
| 2   | Lively     | Supported        | Densest areas in budget score 0.60–0.91 (county average 0.31)   |
|     |            |                  | Recent renovations too rare (≤ 5%) to say anything              |
| 3   | Timing     | Partly confirmed | Quiet months (Nov – Feb): $431,700 vs $457,000 (−5.5%)          |
|     |            |                  | Per sq ft also lower: $235.56 vs $247.06 · Spearman r = 0.78    |
|     |            |                  | But prices overlap almost completely, and the market was rising |

---

## 7. Key Insights

| #   | Question  | Insight                                                             | Evidence     |
| --- | --------- | ------------------------------------------------------------------- | ------------ |
| 1   | How much? | A typical home sold for $450,000; the budget fits the middle market | Exploration  |
| 2   | Where?    | The closer to downtown, the higher the price and price per sq ft    | Hypothesis 1 |
| 3   | Where?    | The densest, liveliest areas in the budget are close to downtown    | Hypothesis 2 |
| 4   | When?     | Quiet winter months were cheaper: −5.5% on the typical price        | Hypothesis 3 |
| 5   | When?     | The winter effect is small, and prices rose over the year           | Hypothesis 3 |

---

## 8. Recommendations for Nicole

| #   | Topic    | Recommendation                                                  | Based on      |
| --- | -------- | --------------------------------------------------------------- | ------------- |
| 1   | Where    | Search within about 10 miles of downtown; widen if nothing fits | Insights 2, 3 |
| 2   | How much | Keep to $250k–$650k and accept a smaller home for the location  | Insights 1, 2 |
| 3   | When     | Start in autumn, buy in winter, have your financing ready       | Insights 4, 5 |

---

## 9. Limitations and Next Steps

- **Only one year of data** (2014–2015). We can't be sure that winter is cheaper every year. Prices are also higher today.
- **Two effects are mixed.** Prices change with the season, but they also went up during the whole year.
- **Distance as the crow flies.** We measured a straight line to downtown, not the real travel time.
- **"Lively" is a guess.** We measured how close together the houses are, not shops, restaurants or events. Some suburbs also look "dense".
- **Only sold houses.** Our data shows houses that were sold, not houses still for sale or people looking to buy. So we can't tell how much competition there is.
- **Few sales, less certainty.** We average "liveliness" per area using only the houses that were sold. Areas with few sales give less reliable results.
- **With more time:** we would add more years of sales, real travel times, and data about the neighbourhood (safety, schools, transport, shops, amenities).
- **Urban intensity is an estimate.** We can only calculate it for houses that were sold, not for every house in the area, so it is not the true density of the neighbourhood.
- We can only make assumptions about the urban density based on the data that we have,
- it does not represent the true urban intensity but only the urban intensity between houses that are up for sale.
- Lots of houses for sale in the vicinity -> higher urban intensity.
- One house for sale in a very crowded part of the city -> lower urban intensity.

---

## 10. Repository Structure

| File / Folder                                                 | Description                                                                             |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [**01 - Assignment**](01_assignment.md)                       | The project brief and list of clients.                                                  |
| [**02 - Workflow**](02_workflow.md)                           | The EDA workflow we followed.                                                           |
| [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb)  | Connects to PostgreSQL (SQLAlchemy + psycopg2), joins the two tables and saves the CSV. |
| [**04 - EDA**](04_eda.ipynb)                                  | **Main notebook:** exploration, cleaning, hypotheses 1–3, conclusions.                  |
| [**Column Names**](column_names.md)                           | Data dictionary.                                                                        |
| [**[slides file name].pdf**]([slides file name].pdf)          | Presentation for the client (PDF export).                                               |
| [**data/**](data/)                                            | Where the CSV is saved. Data files are **not** committed to git.                        |
| [**.env.example**](.env.example)                              | Template for the database credentials.                                                  |
| [**pyproject.toml**](pyproject.toml) / [**uv.lock**](uv.lock) | Project dependencies.                                                                   |

---


## 11. References

- [House Sales in King County dataset](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction)
- [Pandas user guide](https://pandas.pydata.org/docs/user_guide/index.html)
- [Seaborn tutorial](https://seaborn.pydata.org/tutorial.html)
- [Plotly Express documentation](https://plotly.com/python/plotly-express/)
- [SQLAlchemy documentation](https://docs.sqlalchemy.org/en/20/)
- [EDA Checklist](https://github.com/neuefische/datascience-infographics/blob/main/EDA_Checklist.md)
- [Tips for data science presentations](https://www.dataknowsall.com/storytelling.html)