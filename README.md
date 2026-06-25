# CodeAlpha_NetflixEDA

Exploratory Data Analysis (EDA) on the **Netflix Movies and TV Shows** dataset, completed as part of the **CodeAlpha Data Analytics Internship** (Task 2: EDA).

## 📌 Objective

Explore the structure of Netflix's content catalog and uncover patterns in content type, growth over time, genres, countries, ratings, and durations.

## 📂 Dataset

- **Source:** [Netflix Movies and TV Shows Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows) (Kaggle)
- **Size:** 8,807 titles, 12 columns
- **Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

## 🛠 Tools & Libraries

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Analysis Performed

1. Initial data inspection (shape, data types, sample rows)
2. Missing value analysis
3. Data cleaning (handling nulls, parsing dates, splitting duration field)
4. Movies vs TV Shows distribution
5. Content growth over time (titles added per year)
6. Top genres on the platform
7. Top countries producing content
8. Content ratings distribution
9. Duration analysis (movie length, TV show seasons)
10. Key insights and conclusions

## 📊 Key Insights

- Movies make up ~70% of the catalog vs ~30% TV Shows.
- Content additions peaked in 2019, with a slight dip in 2020–2021 (likely pandemic-related).
- The US and India are the top two content-producing countries.
- Drama, Comedy, and International content dominate by genre.
- TV-MA is the single largest content rating, indicating a mature-audience skew.
- Most TV shows (~67%) run for only one season.

## 🚀 How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook netflix_eda.ipynb
   ```

## 👤 Author

Tejasri Gidituri — CodeAlpha Data Analytics Intern

## 🏷 Submission

This project is submitted as part of the CodeAlpha Data Analytics Internship Task 2 (Exploratory Data Analysis).
