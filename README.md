# Churn Analysis — Power BI Dashboard

## Project Description

The **Churn Analysis** project detects customer churn patterns and predicts customers likely to churn using **SQL → Python → Power BI**.

Raw data (`Customer_Data.csv`) was cleaned in SQL (nulls replaced) and saved as `Prod_Churn`. Two SQL views ("Stay" and "Joined") were combined into **`Churn Prediction Data`** for modeling. Predictions from a Jupyter Notebook were exported as `Joined Prediction Data.csv` and visualized in Power BI.

## Tools & Technologies

* SQL
* Python (Jupyter Notebook)
* Power BI

## Main Features

* Data cleaning and transformation in SQL to ensure data quality.
* Created SQL views to separate "Stay" and "Joined" customers for focused analysis.
* Interactive **Summary Dashboard** (Power BI) showing churn rates, demographics, tenure, and behavior metrics.
* **Prediction Dashboard** (Power BI) visualizing model outputs identifying customers at risk of churn.
* Integrated predictive output (`Joined Prediction Data.csv`) into Power BI for actionable insights.

## Datasets

* `Customer_Data.csv` — Raw input data
* `Prod_Churn` — Cleaned SQL dataset
* `Churn Prediction Data` — Combined SQL view for modeling
* `Joined Prediction Data.csv` — Model predictions used in Power BI

## Dashboard Visuals

Below are the dashboard images used in this repository. **Make sure both image files are placed in an `images/` folder at the repository root** with the exact filenames shown below so GitHub renders them correctly.

```
/images/summary_dashboard.png
/images/prediction_dashboard.png
```

If images are not present in the repo or the path is incorrect, GitHub will show broken or empty image placeholders. To center images on the README and provide captions, the following markdown (or the equivalent HTML) is used:

### Summary Dashboard

<p align="center">
  <img src="images/summary_dashboard.png" alt="Summary Dashboard" width="800">
</p>

*Caption: Summary view showing churn trends and key metrics.*

### Prediction Dashboard

<p align="center">
  <img src="images/prediction_dashboard.png" alt="Prediction Dashboard" width="800">
</p>

*Caption: Prediction analysis integrating model output (`Joined Prediction Data.csv`) to surface high-risk customers.*

## Key Insights

* Overall churn rate observed: **27%**
* Customers with **month-to-month contracts** show the highest churn rate.
* **Fiber optic** users tend to churn more compared to **DSL** customers.
* Customers with **shorter tenure** and **manual payment methods** are more likely to churn.
* Predictive analysis identified **381 high-risk customers**, providing clear retention focus areas.

## How to view / reproduce

1. Clone the repository.
2. Put `Customer_Data.csv` in the `/data` folder (or update SQL ingestion path).
3. Run SQL scripts to create `Prod_Churn` and the two views for "Stay" and "Joined".
4. Run the Jupyter Notebook to generate `Joined Prediction Data.csv`.
5. Open the provided Power BI file (`.pbix`) and refresh data sources (point to the cleaned datasets / CSVs).

## Author

**Madan N** — Data Analyst
📧 [madan23112002@gmail.com](mailto:madan23112002@gmail.com)
💼 [LinkedIn](https://www.linkedin.com/in/madan-n-4a1a80327/)

---

*Note:* All datasets and visuals used are for learning and analytical demonstration purposes.
