# Telecom Customer Churn Analysis (Power BI)

An interactive business intelligence and data analytics project built in Microsoft Power BI (`Churn Analysis.pbix`) using telecommunications customer data. This 3-page report explores customer attrition patterns, service usage, regional demographics, and key churn drivers to support data-driven retention strategies.

## 📊 Report Overview

* **Multi-Page Storytelling:** Organized into **3 dedicated report pages** covering high-level executive KPIs, churn driver breakdowns, and demographic/geographic insights.
* **Bookmark-Driven Navigation:** Incorporates **3 pre-configured bookmarks** for seamless view switching and guided interactive exploration.
* **Modern UI Design:** Styled with the Microsoft **Fluent2** base theme (`Fluent2-CY26SU11`) for clean visual hierarchy and readability.

---

## 📂 Datasets Included

The repository includes the full relational source data used to build the Power BI data model:

* **`telecom_customer_churn.csv`** — Core customer-level dataset containing demographics, account tenure, subscribed services, billing details, and churn status/reasons.
* **`telecom_zipcode_population.csv`** — Geographic lookup table mapping customer zip codes to local population figures for regional penetration and churn density analysis.
* **`telecom_data_dictionary.csv`** — Reference guide defining every field, data type, and business metric across the dataset.

---

## 🛠️ Tech Stack & Features

* **BI Tool:** Microsoft Power BI Desktop
* **Data Modeling:** Star-schema relationships linking customer records with zip-code population demographics, enriched with DAX measures and calculated columns.
* **Interactivity:** Dynamic slicers, cross-filtering, custom tooltips, and report bookmarks.

---

## 🚀 How to Use

1. **Prerequisites:** Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. **Clone the Repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/telecom-customer-churn-powerbi.git
