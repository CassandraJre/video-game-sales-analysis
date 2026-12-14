# Video Game Sales Analysis (R + WEKA)
 
A data mining course project at Worcester State University (CS 453, Data Mining), done with Eyerusalem Orlandini. We cleaned and analyzed a dataset of **64,016 video game releases from 1971 to 2024**. We used R for visualization and statistics, and WEKA to test machine learning models.
 
 
## Dataset
 
[Video Game Sales & Industry Data (1980–2024)](https://www.kaggle.com/datasets/bhushandivekar/video-game-sales-and-industry-data-1980-2024) on Kaggle, originally from VGChartz. It has 64,016 rows and 14 attributes, covering 81 consoles, 20 genres, 3,383 publishers, and 8,863 developers. Sales are in millions of copies, split by region: North America, Japan, PAL (Europe/Africa), and Other.
 
## Tools
 
- **R / RStudio:** data cleaning, base R plots, `ggplot2`, `corrplot`
- **WEKA 3.8.6:** classification and regression, tested with 5-, 10-, and 20-fold cross-validation and 50%/66% percentage splits
 
## Data cleaning
 
- Dropped columns that didn't help find patterns (image links, titles, update dates).
- Handled heavy missing data: 57,338 missing critic scores, 45,094 missing total sales, and 7,051 missing release dates. In R we used `pairwise.complete.obs` and `na.omit()`. For WEKA we exported missing values as `?`.
- Grouped 81 consoles into 7 console families (PlayStation, Xbox, Nintendo, Sega, PC, Mobile, Other).
- Grouped release years into 5-year eras, and grouped rare developers and publishers in WEKA (`MergeInfrequentNominalValues`).
- Binned total sales into three equal-sized classes (low / medium / high).
 
## Key findings
 
**Regional sales**
- North America accounts for **50.7%** of all copies sold, followed by Europe/Africa (29.0%), Japan (10.4%), and the rest of the world (9.9%).
- North American sales track global sales closely (**r = 0.91**). Japanese sales barely do (**r = 0.21**), so Japan's market behaves very differently from the rest of the world.
- Role-Playing is the only major genre where Japan makes up a large share of sales.
 
**Sales over time**
- Sales grew from the mid-1990s and peaked around **2008–2009** at over 500 million copies per year. The drop after 2019 is partly because recent games' sales data is still incomplete.
 
**Hits vs. typical games**
- The median game sells about **0.12 million** copies, but the mean is **0.35 million** (95% CI: 0.338–0.361). A small number of blockbusters pull the average up.
- The top developers are dominated by sports (EA Canada, EA Tiburon, Visual Concepts) and shooter studios (Treyarch, Infinity Ward).
 
## Machine learning results (WEKA)
 
| Question | Best model | Accuracy / result | Baseline |
|---|---|---|---|
| Predict a game's **sales level** (low / med / high) | J48 decision tree | **59.1%** | 33% (3 equal bins) |
| Predict **genre** from developer | J48 / 1-NN | **~51.6%** | — |
| Predict **console family** | PART rules | **39.8%** | 27.6% (ZeroR) |
| Predict **release era** from genre | J48 / REPTree | **28.8%** | 24.1% (ZeroR) |
| Predict **total sales** (regression) | Random Tree | r = **0.54** | — |
 
Takeaways:
- **Publisher and developer matter most for sales.** Removing them cut the regression correlation roughly in half (from about 0.50 to about 0.24).
- **Simpler models are often the better trade-off.** OneR's 12 rules came within about 7 points of PART's 478 rules for predicting console family. PART matched J48's sales-level accuracy with a much smaller model.
- For the sales-level classifier, low and high sellers separate well, but mid-range games overlap with both.
 
## Repository contents
 
```
├── README.md
├── Video_Games_Sales_Report.pdf   # full write-up with all charts, tables, and annotated code
```
 
## Authors
 
- **Cassandra Jreij** ([@CassandraJre](https://github.com/CassandraJre))
- **Eyerusalem Orlandini**
