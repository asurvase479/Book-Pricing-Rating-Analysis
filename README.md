# Book-Pricing-Rating-Analysis
An end-to-end data science project that scrapes real-world book data from [Books to Scrape](https://books.toscrape.com/), cleans and engineers features, explores pricing and inventory patterns, tests machine learning models for price prediction, and presents the findings in an interactive Power BI dashboard.

## Project Overview
The project covers the full data science workflow, from data acquisition to business intelligence:

**Web Scraping → Data Cleaning → Feature Engineering → Exploratory Data Analysis → Machine Learning → Power BI Dashboard → Business Insights**

## Project Objectives
- Collect real-world book data through web scraping.
- Clean and preprocess the raw data.
- Engineer features for price, stock and description analysis.
- Perform exploratory data analysis (EDA) to find trends and patterns.
- Test whether book price can be predicted from the available features.
- Build an interactive Power BI dashboard for inventory and pricing insights.
- Provide data-driven business recommendations.

## Dataset Information
- **Source:** [books.toscrape.com](https://books.toscrape.com/), a demo site built for scraping practice. Its prices and ratings are randomly assigned, so the results are illustrative.
- **Records:** 1,000 books across all 50 catalogue pages.
- **Raw columns:** Name, Description, UPC, Price, Availability, Availability_count, Reviews, URL.

### Engineered Features
| Feature | Description |
|---|---|
| Price Category | Cheap (< 20), Medium (20–40), Premium (> 40) |
| Stock Status | Low stock (≤ 10 units) = 0, higher stock = 1 |
| Has Description | 1 if a description exists, otherwise 0 |
| Description Length | Character count of the description |
| Book Name Length | Character count of the title |

## Tools & Technologies
| Area | Tools |
|---|---|
| Programming & analysis | Python, Pandas, NumPy |
| Web scraping | Requests, BeautifulSoup |
| Visualization | Matplotlib, Seaborn, Power BI (DAX) |
| Machine learning | Scikit-learn (Linear Regression, Random Forest Regressor) |

## Project Workflow

### 1. Web Scraping
- Looped through all 50 catalogue pages and collected each book's product URL.
- Visited each product page and extracted the name, description, UPC, price, availability, reviews and URL.
- Saved the results to `books_data.csv`.

### 2. Data Cleaning
- Removed the stray `Â£` encoding characters from `Price` and converted it to float.
- Stripped leading and trailing whitespace from all text columns.
- Checked for nulls (only 2 missing descriptions) and duplicates (none).
- Imputed the missing `Description Length` values with the median (1,354).

### 3. Feature Engineering
Created Price Category, Stock Status, Has Description, Description Length and Book Name Length (see table above).

### 4. Exploratory Data Analysis
- Correlation heatmap, bar and pie charts, histograms with KDE, and scatter plots.
- Top 10 most expensive, cheapest, most available and least available books.

### 5. Machine Learning
- Target: **Price**. Features: Availability_count, Description Length, Book Name Length, Stock Status, Has Description.
- Price Category was excluded to avoid data leakage, and Reviews was excluded because it contains only zeros.
- 80/20 train-test split with a scaled Linear Regression baseline and a Random Forest Regressor (200 trees).

### 6. Power BI Dashboard
An interactive dashboard summarizing inventory and pricing, described below.

## Key Findings

### Data Overview
| Metric | Value |
|---|---|
| Total books | 1,000 |
| Missing descriptions | 2 |
| Duplicate records | 0 |
| Availability per book | 1–22 units (mean ≈ 8.6) |

### Pricing & Inventory
- Prices are spread fairly evenly between about 10 and 60.
- **Premium (403)** and **Medium (401)** books each make up about 40% of the catalogue; **Cheap** books make up 19.6% (196).
- **58.2% of books (582)** are low stock (≤ 10 units).
- Average price per category is roughly 15 (Cheap), 30 (Medium) and 50 (Premium).
- The `Reviews` column is zero for every book, so it carries no information.

### Correlation Analysis
- Price has near-zero correlation with availability, description length and title length.
- The only strong correlations are between derived pairs (Price and Price Category, 0.92; Availability_count and Stock Status, 0.92).
- Pricing is not driven by stock level, description length or title length in this dataset.

### Machine Learning Results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 12.83 | 14.67 | -0.0239 |
| Random Forest | 13.13 | 15.53 | -0.1475 |

- Both models have negative R², so they predict worse than simply using the average price.
- The Random Forest feature importances (Description Length ≈ 0.45, Book Name Length ≈ 0.33, Availability ≈ 0.19) are misleading, because the model found no real predictive pattern.
- Predictions cluster around 25–45 regardless of the actual price.

## Power BI Dashboard
The dashboard is a dark-themed, single-page report with orange and gold accents.

- **KPI cards:** Total Books, Total Inventory, Average Price (35.07), Books In Stock and Books Out of Stock (built with DAX measures such as `COUNTROWS`, `SUM`, `AVERAGE` and `CALCULATE`).
- **Charts:**
  - Price category distribution by stock status (clustered column)
  - Top 5 most expensive books (bar, Top N)
  - Price category distribution (donut)
  - Average inventory by price category (pie)
  - Stock status distribution (donut)
  - Top 3 books by description length (bar)
- **Slicers:** Book Name, Price Category and Stock Status.
- **Key Insights box:** summarizes the main findings.

**Dashboard insights**
- Premium and Medium books account for nearly 80% of the catalogue and hold the highest inventory, showing a focus on mid-to-high-value books.
- About 71% of inventory is in stock, which reflects healthy availability but also highlights restocking opportunities.

## Business Recommendations
- **Dynamic pricing:** adjust prices based on demand, seasonality and competitor pricing instead of fixed tiers.
- **Personalized recommendations:** suggest books from purchase and browsing history to raise average order value.
- **Bundles and discounts:** use combo and series deals to move slow-selling stock.
- **Ratings-driven visibility:** feature highly rated books on the homepage and category pages.
- **Restock proactively:** prioritize the 58% of books with low stock.
- **Collect richer data:** add real ratings, review counts, sales and customer behavior to enable meaningful predictive modeling.

## Limitations
- The data comes from a demo site with randomly assigned prices and ratings.
- The scraper did not capture star ratings or categories, and the `Reviews` field is empty.
- The available features cannot predict price (negative R²), so the models are not usable for decision-making.

## Conclusion
This project demonstrates an end-to-end data science workflow from web scraping to business intelligence. The analysis shows that price is independent of stock level, description length and title length, and that predicting price needs richer features such as ratings, reviews, sales and customer engagement. The dashboard turns the cleaned data into clear inventory and pricing insights.

## Repository Structure
```
book-inventory-pricing-analysis/
│
├── data/
│   ├── books_data.csv
│   └── cleaned_books_data.csv
├── notebooks/
├── dashboard/
│   └── Book_Price_Analysis.pbix
├── reports/
│   └── Data_Science_Capstone_Project_Report.pdf
├── images/
├── README.md
└── requirements.txt
```
<img width="1331" height="740" alt="image" src="https://github.com/user-attachments/assets/13f994a5-92e7-4e65-af41-40863c31430f" />


## Author
**Aishwarya Survase**
