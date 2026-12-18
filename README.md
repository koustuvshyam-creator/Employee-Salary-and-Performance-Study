# Employee-Salary-and-Performance-Study
Markdown
# Employee Salary and Performance Study

An exploratory data analysis (EDA) and visualization project built in Python to examine how workplace factors, training, and demographics relate to employee performance and workforce trends.

## 📌 Project Overview
This project uses employee records (`Koustuv_Shyam.xlsx`) to practice end-to-end data analysis workflows—from data loading and cleaning to generating clear, informative visualizations in a Jupyter Notebook (`Koustuv_Shyam's_IBM_PROJECT_ipynb.ipynb`).

## 📂 Repository Contents
- **`Koustuv_Shyam.xlsx`** — Source dataset containing employee records (including work mode, performance scores, training hours, education level, age, and joining month).
- **`Koustuv_Shyam's_IBM_PROJECT_ipynb.ipynb`** — Complete Python notebook covering data preprocessing and visual analysis.

## ⚙️ Methodology & Workflow
1. **Data Loading:** Loaded the Excel dataset into a `pandas` DataFrame inside Google Colab.
2. **Data Cleaning:** Removed duplicate rows and dropped null/missing values to create a clean working dataset (`df_clean`).
3. **Visualizations & Analysis:**
   - **Bar Plot:** Compares the **mean Performance Score** across different **Work Modes** to evaluate how remote, hybrid, or on-site arrangements relate to output.
   - **Scatter Plot:** Examines the relationship between **Training Hours** and **Performance Score** to see whether more training corresponds to higher performance.
   - **Box Plot:** Shows the distribution and spread of **Training Hours** grouped by **Education Level**.
   - **Line Plot:** Tracks the **median Age** of employees across each **Joining Month** to observe hiring demographic trends over time.

## 🛠️ Tools & Libraries
- **Python 3**
- **Pandas** (data loading, cleaning, grouping, and aggregation)
- **Matplotlib / Data Visualization** (titled and axis-labeled charts)
- **Google Colab / Jupyter Notebook**

## 🚀 How to Run
1. Upload `Koustuv_Shyam.xlsx` to your Colab environment (or place it in the same directory as the notebook).
2. Open `Koustuv_Shyam's_IBM_PROJECT_ipynb.ipynb` in Google Colab or Jupyter Notebook.
3. Run the cells sequentially to clean the dataset and reproduce all four visualizations.
