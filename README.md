# BlinkIT Grocery Sales Analysis

A Python analysis of BlinkIT grocery sales across 1,559 items, 10 outlets, and 3 location tiers, completed as a Sapphire IQ student project.

## Project structure

```
BlinkIT-Grocery-Sales-Analysis/
├── BlinkIT_Grocery_Sales_Analysis.ipynb   # full analysis
├── data/
│   └── BlinkIT_Grocery_Data.xlsx          # input data (see note below)
├── requirements.txt                       # Python packages
├── .gitignore
└── README.md
```

## Setup

1. Clone the repository and open the project folder.
2. Install the packages:
   ```
   pip install -r requirements.txt
   ```
3. Place `BlinkIT_Grocery_Data.xlsx` in the `data` folder.
4. Open `BlinkIT_Grocery_Sales_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Choose **Kernel → Restart & Run All**.

The notebook reads the data with a relative path, so it runs from any location as long as the folder structure above is kept.

## Objectives

The analysis follows the four objectives in the Sapphire IQ brief:

1. **Understand the business and its sales performance:** product types, outlets and locations, total sales, and ratings.
2. **Make sure the information is reliable:** missing values, repeated records, unusual values, and consistent labels.
3. **Find out what drives sales:** product types, outlet types, and the connection between sales and visibility, weight, rating, and outlet characteristics.
4. **Help management decide:** concentration of sales, location tiers, low-selling items, and recommendations.

## Key findings

- **Products:** the file has 16 product types. Household, Dairy, Starchy Foods, and Snack Foods have the highest average sales per row. Baking Goods is clearly lowest, at about 126.
- **Outlets and locations:** outlet type and location tier make almost no difference to average sales per row, which is about 141 in every group. Totals mostly reflect how many outlets and listings each group has.
- **Item identity:** knowing an item predicts its sales to within about 1 unit on average (leave-one-out error of 1.12), compared with about 53 when guessing the overall average (52.56).
- **Visibility, weight, and rating:** none has a meaningful connection with sales. Correlations are below 0.03, both overall and within each item.
- **Concentration:** the top 10 items account for 1.8% of total sales, and 467 of 1,559 items are needed to reach half of sales. No single product drives revenue.
- **Weak items:** ten items with at least 5 rows average about 32 to 35 per row. They are stocked in 5 to 8 outlets each, so the low sales appear across those outlets.

Total sales for the file are 1,201,681.49 across 8,523 item-outlet rows.

## Recommendations

1. **Review the ten low-selling items first.** Check their selling price, cost, and margin. A low sales figure may reflect a low-value product or a pricing problem.
2. **Check the pattern across the full catalog** before acting on any single item. Ten items out of 1,559 is a small group, and each has only 5 to 8 rows.
3. **Focus product decisions on items rather than outlets or locations.** Item identity drives sales in this file, while outlet and location differences are negligible.
4. **Fix data collection at the source:** missing item weights, zero visibility values, and conflicting outlet sizes for OUT010, OUT017, and OUT045.

## Data notes and limitations

- **Item Weight:** 1,463 values were missing. Each item has one consistent weight, so the gaps were filled from that item's other rows.
- **Item Fat Content:** five spellings for two categories (Low Fat and Regular) were standardized.
- **Outlet Size:** conflicts for OUT010, OUT017, and OUT045, so size was not used for grouping.
- **Item Visibility:** 526 rows have zero visibility, which is probably missing data. They are excluded from visibility analysis only. Including or excluding them does not change the sales findings.
- **Rating:** the same item can have different ratings at different outlets, so rating describes an item at one outlet, not a product-wide score.
- **Missing context:** the file has no price, stock, promotion, or date columns. Causes of sales differences and trends over time cannot be measured.
- **Data source:** sales are unusually uniform within items. Confirm the source of the data before treating these results as real-world figures.

## Author

Madheshwaran S, Computer Science Engineering student at SVCE, Chennai.
