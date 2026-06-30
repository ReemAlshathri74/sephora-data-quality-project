# Sephora Products & Skincare Reviews – Data Quality Project

A data quality assessment of the **Sephora Products and Skincare Reviews** dataset, performed as part of the IS346 course (Phase 3). The project profiles the dataset and evaluates it across four core data quality dimensions: **Completeness, Uniqueness, Validity, and Consistency**.

## 👥 Team
- Ashwaq Almuhayasin — [@a117q](https://github.com/a117q)
- Reem Alshathri — [@ReemAlshathri74](https://github.com/ReemAlshathri74)

## 📌 Project Overview
This notebook walks through a complete data quality audit of Sephora's product catalog data, combining statistical profiling with visualizations to surface issues such as missing values, duplicate records, invalid formats, and logical inconsistencies.

## 🔍 What's Inside

| Section | Description |
|---|---|
| 1. Data Loading & Exploration | Initial look at dataset shape, structure, and types |
| 2. Data Profiling | Min, max, and average values for key numeric columns (price, rating, loves count) + outlier detection via boxplots |
| 3.1 Completeness | Identifies missing values across all columns and visualizes them |
| 3.2 Uniqueness | Detects exact duplicate rows and duplicate product IDs |
| 3.3 Validity | Checks the `size` column for invalid text formats and validates `rating` falls within 0–5 |
| 3.4 Consistency | Flags sale prices greater than regular prices and inconsistent brand name formatting |

## 🛠️ Tech Stack
- Python 3
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## 📂 Dataset
This project uses the **Sephora Products and Skincare Reviews** dataset (`product_info.csv`), originally sourced from [Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews). Due to file size, the dataset is not included in this repo — download it from Kaggle and place it in the working directory (or update the file path in the notebook) before running.

## ▶️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Download `product_info.csv` from Kaggle and place it in the project folder (update the path in the notebook if needed).
4. Open and run the notebook:
   ```bash
   jupyter notebook Sephora_Data_Quality.ipynb
   ```

## 📊 Key Findings
- Several columns (notably `ingredients`) have a meaningful percentage of missing values.
- The dataset contains duplicate rows/product IDs to be aware of before analysis.
- A small number of entries in the `size` column use non-numeric (text) formats.
- A handful of records show sale prices exceeding regular prices, and some brand names contain leading/trailing whitespace.

## 📄 License
This project is for educational purposes (IS346 coursework).
