# Supermarket Sales Analysis

**IBM SkillsBuild Data Analytics with AI — Academic Internship 2026 (BharatCares x AICTE)**

## Project Description
This project analyzes supermarket sales transaction data to uncover insights about top-selling
products, branch performance, category performance, popular payment methods, and customer
ratings, in order to support data-driven business decisions.

## Dataset
- File: `supermarket_sales.csv`
- Rows: 500 transactions
- Columns: `InvoiceID`, `Date`, `Branch`, `City`, `Category`, `Product`, `CustomerType`,
  `PaymentMethod`, `Quantity`, `UnitPrice`, `Sales`, `Rating`
- Dataset link: *add the link to your dataset here (e.g. Kaggle, Google Drive, or GitHub raw link)*

## Technologies Used
- Python 3
- pandas, numpy — data handling
- matplotlib, seaborn — visualization
- Jupyter Notebook

## Setup / Run Instructions
1. Clone this repository.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Make sure `supermarket_sales.csv` is in the same folder as the notebook.
4. Open and run the notebook:
   ```
   jupyter notebook Supermarket_Sales_Analysis.ipynb
   ```

## Key Insights
- **Top product:** Cheese generated the highest total sales.
- **Top branch:** Branch C (Mumbai) performed best by total sales.
- **Top category:** Beverages had the highest category sales.
- **Most popular payment method:** UPI was used most often.
- **Member vs. Normal spend:** Normal customers had a slightly higher average transaction value than Members.
- **Average customer rating:** Approximately 4.0 out of 5.

## Files in This Repository
| File | Description |
|---|---|
| `Supermarket_Sales_Analysis.ipynb` | Full project code and analysis |
| `requirements.txt` | Python dependencies |
| `supermarket_sales.csv` | Dataset used for analysis |
| `ProjectReport.docx` | Full project documentation |
| `README.md` | This file |
