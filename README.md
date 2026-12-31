# eBay Car Sales Analysis

Exploratory data analysis and data cleaning on used car listings from German eBay (*eBay Kleinanzeigen*) using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Project Overview

This notebook (`Exploring eBay Car Sales Data..ipynb`) cleans raw classifieds data and analyzes pricing, mileage, registration years, and brand-level value across the most common car brands.

## Key Steps Performed

1. **Data Cleaning & Standardization**
   - Converted column names from `camelCase` to `snake_case`.
   - Dropped low-value columns (`num_photos`, `seller`, `offer_type`).
   - Cleaned string-formatted `price` and `odometer` fields (stripping currency/unit characters and converting to integers; renamed `odometer` to `odometer_km`).
   - Parsed and inspected `date_crawled`, `ad_created`, and `last_seen` distributions.
   - Filtered out invalid `registration_year` values outside `1900–2016`.
2. **Brand & Value Analysis**
   - Filtered to brands representing more than 5% of total listings.
   - Computed mean price and mean mileage (`odometer_km`) per brand.
   - Calculated a value metric (`price_per_km`) comparing average price relative to mileage.
3. **Visualizations**
   - Horizontal bar charts for average price and average mileage by brand.
   - Scatter plot of price vs. mileage.
   - Box plots of price and mileage distributions across top brands.

## Repository Contents

- `Exploring eBay Car Sales Data..ipynb` — Full data cleaning, exploration, visualization, and insights notebook.

## Tech Stack

- Python 3
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/princejha082007-pixel/eBay-Car-Sales-Analysis.git
   cd eBay-Car-Sales-Analysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open `Exploring eBay Car Sales Data..ipynb` (ensure the `autos.csv` dataset is in the working directory).
