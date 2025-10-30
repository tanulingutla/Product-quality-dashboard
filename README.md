# Electronics Reviews Analysis

## Overview
This project analyzes **electronic product data** to explore insights about product pricing, availability, and customer satisfaction. Using a real dataset from Kaggle, the goal is to investigate trends, identify anomalies, and present actionable insights through interactive dashboards.

## Dataset
**Source:** [Kaggle – Electronic Products and Prices](https://www.kaggle.com/datasets/datafiniti/electronic-products-prices)  

**Columns include:**
- `id` – Unique product ID  
- `name` – Product name  
- `brand` – Brand of the product  
- `categories` – Product categories  
- `manufacturer` – Manufacturer name  
- `prices.amountMin` – Minimum price  
- `prices.amountMax` – Maximum price  
- `prices.availability` – Stock status  
- `avg_price` – Average price (calculated)  

> The dataset provides real-world electronics pricing and availability data, which is used to simulate product quality and customer satisfaction insights.

## Project Goals
- Analyze product pricing and availability trends.  
- Identify top brands and categories by price and availability.  
- Highlight anomalies or patterns indicating potential quality or availability issues.  
- Build interactive dashboards to communicate insights effectively.

## Tools & Technologies
- **Python 3.x**  
- **Jupyter Notebook** – Analysis and visualization  
- **pandas, numpy** – Data manipulation  
- **matplotlib, seaborn, plotly** – Visualizations  
- **Streamlit** – Interactive dashboards (optional)  
- **Tableau** – Alternative for drag-and-drop dashboards  

## Workflow
1. **Data Cleaning & Preprocessing**  
   - Remove duplicates and handle missing values.  
   - Normalize pricing fields.  
   - Compute `avg_price = (prices.amountMin + prices.amountMax)/2`.  

2. **Exploratory Data Analysis (EDA)**  
   - Price distributions by brand and category.  
   - Availability analysis: in-stock vs out-of-stock products.  
   - Identify anomalies: unusual pricing, low availability, or high variability.  

3. **Interactive Dashboards**  
   - Visualize insights for stakeholders:  
     - Bar charts: average price per brand/category  
     - Price distributions  
     - Availability heatmaps  
     - Highlight anomalies or trends  

4. **Insights & Recommendations**  
   - Highlight products or categories with potential issues.  
   - Suggest actionable steps to improve availability or pricing strategies.  

5. **Optional Automation**  
   - Simulate automated data pipelines using Python scripts to update dashboards with new data.

## How to Run
1. Clone the repository:  
```bash
git clone https://github.com/your-username/electronics_reviews_analysis.git
cd electronics_reviews_analysis
