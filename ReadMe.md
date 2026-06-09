# Stack Overflow Developer Survey Analysis via Python & Pandas

## 📌 Project Overview
This project focuses on executing exploratory data analysis (EDA) and advanced statistical parsing on large-scale, real-world data using the official **Stack Overflow Developer Survey**. By leveraging **Python** and the **Pandas** library within an interactive notebook environment, the analysis uncovers global developer trends across demographics, compensation matrices, educational pipelines, and technology adoption—specifically focusing on the popularity and economic footprint of Python.

---

## 🛠️ Tech Stack & Tools
* **Programming Language:** Python 3.x
* **Core Libraries:** Pandas, NumPy
* **Environments:** Jupyter Notebook / Google Colab
* **Dataset Sources:** Stack Overflow Developer Survey Raw Data (`survey_results_public.csv`, `survey_results_schema.csv`)

---

## 🚀 Core Competencies Demonstrated
* **Big Data Ingestion:** Systematically loading, exploring, and memory-managing multi-megabyte survey datasets.
* **Descriptive Statistics:** Evaluation of central tendency metrics (mean, median, mode) and quantile distribution analysis (75th percentile filters).
* **Data Sanitization & Integrity:** Auditing and treating missing values (`NaN`/`NULL`) without introducing statistical skew.
* **Advanced Vectorized Querying:** Multi-indexed logical masking, string pattern matching (`.str.contains()`) for multi-select responses, and intersection mapping using Python `sets`.
* **Data Aggregation & Reshaping:** Implementing complex Split-Apply-Combine paradigms via multi-field `.groupby()` and custom aggregates.

---

## 📂 Project Architecture & Tasks

### Pre-requisites & Setup
Before processing, raw data schemas are verified using `survey_results_schema.csv` to map out targeted column structures and prevent data-type mismatches during loading.

### Task 1: Dataset Volume Audit
* **Objective:** Determine the absolute boundary scale of the dataset by calculating total respondent participation.

### Task 2: Survey Response Integrity & Data Completeness
* **Objective:** Isolate data-complete rows where respondents answered every question outlined in the schema.

### Task 3: Descriptive Analysis of Professional Experience
* **Objective:** Analyze professional developer lifecycles by calculating the mean, median, and mode metrics for the `WorkExp` field.

### Task 4: Remote Work Market Share Extraction
* **Objective:** Isolate and quantify the sub-segment of global developers currently operating in fully remote workspace models.

### Task 5: Python Market Penetration Assessment
* **Objective:** Calculate the exact global percentage of developers actively programming in Python, accounting for string-delimited multiple-choice variations.

### Task 6: Educational Pipeline Analysis (Online Training Footprint)
* **Objective:** Filter and extract the volume of software engineers who utilized online courses as a core pillar of their professional training pipeline.

### Task 7: Geographical Compensation Analytics for Python Engineers
* **Objective:** Construct a regional breakdown analyzing the mean and median annual compensation (`ConvertedCompYearly`) exclusively for active Python developers.

### Task 8: Educational Profiling of High-Earning Anomalies
* **Objective:** Isolate the top 5 highest-compensated global survey respondents and extract their academic credentials.

### Task 9: Age-Cohort Popularity Matrix for Python
* **Objective:** Breakdown the distribution of Python adoption rates normalized across isolated age categories.

### Task 10: High-Income Remote Industry Classifications
* **Objective:** Target remote developers residing within the top 75th percentile of global survey compensation and discover the most dominant business industries within this demographic.

---

## 📈 Key Findings & Insights

* **Python Popularity:** Python maintains a dominant market share, appearing in over 37,54% of multi-choice developer technology responses (18466 response).
* **The Remote Shift:** Highly-compensated developers (75th percentile) work entirely remotely, with the highest concentration found in the Software Development, Fintech, and Healthcare.

