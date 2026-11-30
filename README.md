# 📊 PR 1 Superstore Sales Dashboard (Power BI)

> A Power BI project that cleans the Superstore Sales dataset in Power Query and turns it into an interactive 2-page dashboard with KPI cards, bar charts, slicers, filters, a theme and cross-filtering.

---

## 🎥 Project Video

▶️ **[Click here to watch the project video](https://drive.google.com/file/d/1hnwAaA14a8rO-_iERvm6Rn5d1OfS7lpn/view?usp=sharing)**

In this video I show my face and my Power BI screen, and I explain all 13 tasks step by step.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Tools Used](#️-tools-used)
- [Tasks Performed](#-tasks-performed)
- [Dashboard Pages](#-dashboard-pages)
- [Screenshots](#-screenshots)
- [Key Observations](#-key-observations)
- [Assumptions and Limitations](#️-assumptions--limitations)
- [Project Structure](#-project-structure)
- [How to Open the Project](#️-how-to-open-the-project)
- [What I Learned](#-what-i-learned)
- [Conclusion](#-conclusion)

---

## 📌 Project Overview

Raw sales data is hard to read. It becomes useful only when it is cleaned and shown in a clear way.

**PR 1** is a Power BI practical report for **Red & White Skill Education**. I used the Superstore Sales dataset and completed all 13 tasks in Power BI Desktop.

The project includes:

- 🔌 Connecting a CSV file to Power BI
- 🧹 Cleaning data in Power Query Editor (8 applied steps)
- 🔢 4 KPI cards
- 📊 2 bar charts
- 🎚️ 2 slicers (Region and Category)
- 🔎 Page filter and visual filter
- 🎨 Formatting, page size, background and theme
- 📄 A second page with a data table
- 🔗 Cross-filtering using Edit Interactions

---

## 🎯 Objectives

1. Connect the Superstore dataset to Power BI.
2. Explore the Power Query Editor.
3. Clean and transform the data.
4. Explore the Fields pane and the Visualizations pane.
5. Create KPI cards for the main numbers.
6. Create bar charts and format them.
7. Add slicers and filters.
8. Format the report page and apply a theme.
9. Set visual interactions (cross-filtering).
10. Record a video and upload the project to GitHub.

---

## 🗃️ Dataset

| Item | Details |
|------|---------|
| Name | Sample Superstore Sales Dataset |
| Source | [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| Format | CSV |
| Rows | About 9,994 (before filters) |
| Query name in Power BI | `cleaned_superstore` |

**Main columns used:** Order Date, Ship Date, Ship Mode, Segment, City, State, Region, Category, Sub Category, Product, Customer, Sales, Quantity, Discount, Profit.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 📊 Power BI Desktop | Building the dashboard |
| 🧹 Power Query Editor | Cleaning and transforming data |
| ☁️ Google Drive | Storing the project video |
| 🐙 GitHub | Hosting the project |

---

## 🔍 Tasks Performed

### 🔌 Task 1 and 2: Connect Data and Explore Power Query

| Step | What I did |
|------|-----------|
| Connect | Home → Get Data → Text/CSV → selected the Superstore file → Transform Data |
| Explore | Identified Queries pane, Data Preview and Applied Steps |
| Data checks | Turned on Column Quality, Column Distribution and Column Profile |
| M code | Observed the formula bar for each step |

### 🧹 Task 3: Table Transformations (Power Query)

| Step | Action | Purpose |
|------|--------|---------|
| 3.1 | Renamed 3 columns: `Sub-Category` → `Sub Category`, `Customer Name` → `Customer`, `Product Name` → `Product` | Easy to read names |
| 3.2 | Changed data types: Order Date and Ship Date to Date, Sales, Discount and Profit to Decimal, Quantity to Whole Number | Correct calculations |
| 3.3 | Checked null values in Sales and Profit | Column Quality showed 0% empty, so no rows were removed |
| 3.4 | Filtered Segment to keep only Consumer and Corporate | Home Office rows removed |
| 3.5 | Split `Order ID` by the `-` delimiter into 3 columns | Order ID.1, Order ID.2, Order ID.3 |
| 3.6 | Removed Row ID, Country and Postal Code | Not needed for analysis |
| 3.7 | Close & Apply | Loaded the cleaned data into the model |

Total applied steps in Power Query: **8**.

### 👀 Task 4 and 5: Fields Pane and Visualizations Pane

| Task | What I did |
|------|-----------|
| 4 | Checked all loaded columns, found Σ (number) columns and text columns, and dragged Sales to the canvas |
| 5 | Identified the Visualizations pane, checked the visual icons and inserted a blank Card |

### 🔢 Task 6: KPI Cards

| Card | Field | Aggregation |
|------|-------|-------------|
| Total Sales | Sales | Sum |
| Total Profit | Profit | Sum |
| Total Quantity | Quantity | Sum |
| Average Discount | Discount | Average |

All 4 cards are placed together at the top of the page.

### 📊 Task 7: Bar Charts

| Chart | Axis | Value |
|-------|------|-------|
| Total Revenue By Product Category | Sub Category | Sum of Sales |
| Profit By Region | Region | Sum of Profit |

Data labels are turned on and both charts are sorted in descending order.

### 🎨 Task 8: Format Visuals

| Item | Done |
|------|------|
| Titles | A clear title on every visual |
| Colours | Red `#CC0000` for the sales chart and dark grey `#4A4A4A` for the profit chart |
| Data labels | Turned on and formatted |
| KPI values | Big, bold card values |
| Subtitle | `FY 2024 · Consumer & Corporate Segments` on the sales chart |
| Gridlines | Vertical gridlines removed from the bar charts |

### 🎚️ Task 9: Slicers

| Slicer | Field | Style |
|--------|-------|-------|
| Slicer 1 | Region | Dropdown |
| Slicer 2 | Category | Dropdown |

I tested them by selecting a region and checking that all visuals changed.

### 🔎 Task 10: Filter Panel

| Filter | Scope | Setting |
|--------|-------|---------|
| Ship Mode | Page level | Standard Class and Second Class |
| Sub Category | Visual level (sales chart) | Top 5 by Sales |

### 📐 Task 11: Report Page Formatting

| Item | Setting |
|------|---------|
| Page size | 16:9 |
| Canvas background | Light grey |
| Second page | Table visual with order details |
| Alignment | Visuals arranged with equal spacing |

### 🖌️ Task 12: Theme

I applied a theme from Design → Themes and checked that the colours and fonts changed across the visuals.

### 🔗 Task 13: Visual Interactions (Cross-Filtering)

| Step | Action |
|------|--------|
| 1 | Selected the sales chart and opened Format → Edit Interactions |
| 2 | Set filter or highlight on the other visuals |
| 3 | Clicked a bar and checked that the other chart and the cards changed |

---

## 🖥️ Dashboard Pages

| Page | Content |
|------|---------|
| **Page 1** | Title, 4 KPI cards, Region and Category slicers, Sales bar chart, Profit bar chart |
| **Page 2** | Table with Year, Quarter, Month, Day, Customer, Product, Sum of Sales and Sum of Profit |

---

## 🖼️ Screenshots

### Page 1: Dashboard


![Page 1](Output/page1.png)



### Page 2: Data Table


![Page 2](Output/page2.png)



### Power Query Steps


![Power Query](Output/powerquery.png)



---

## 💡 Key Observations

- After the Segment filter, total sales were about **1.87M** and total profit about **226.10K**.
- After the Ship Mode page filter (Standard Class and Second Class), the cards show about **1.50M** sales, **178.57K** profit, **25K** quantity and an average discount of **0.16**.
- In the sales chart, the Top 5 Sub Categories by sales are **Chairs, Phones, Storage, Tables and Binders**.
- In the profit chart, **West** has the highest profit, followed by **East, South and Central**.
- Clicking a bar changes the other chart and the cards, so cross-filtering works.

---

## ⚠️ Assumptions & Limitations

**Assumptions**

- The Superstore dataset from Kaggle is used as given.
- Only Consumer and Corporate segments are used, as the task asked.
- Row ID, Country and Postal Code are not needed for this analysis.

**Limitations**

- The numbers change when slicers or filters are used, because the page filter keeps only Standard Class and Second Class.
- The `.pbix` file needs Power BI Desktop on Windows.
- The dataset is a practice dataset, not real business data.

---

## 📁 Project Structure

```
PR1_PowerBI/
│
├── 📁 assets
│   └── superstore_theme.json
├── 📁 Dataset
│   └── Sample - Superstore.csv
├── 📁 Output
│   ├── page1.png
│   ├── page2.png
│   └── powerquery.png
├── 📄 PR1_Superstore.pbix
└── 📄 README.md
```

---

## ▶️ How to Open the Project

1. Download or clone the repository.
2. Install **Power BI Desktop** (free, Windows).
3. Open `PR1_Superstore.pbix`.
4. Use the Region and Category slicers and click on the bars to see cross-filtering.
5. If Power BI asks for the data file, point it to the CSV in the `Dataset` folder.

---

## 📚 What I Learned

- How to connect a CSV file to Power BI.
- How to clean data in Power Query (rename, data types, filter, split, remove columns).
- How to create KPI cards and bar charts.
- How slicers and filters change what the visuals show.
- How to format a report with titles, colours, page size and a theme.
- How Edit Interactions controls cross-filtering.
- How to record a project video and upload a project to GitHub with a README.

---

## 📌 Conclusion

This project shows how a raw sales file becomes a clear dashboard:

**Connect → Clean → Visualise → Filter → Format → Interact → Present**

---

## 👨‍💻 Author

**Shyam Gor**

Power BI Learner

---

## 🙏 Acknowledgement

This project was created for learning, based on the Power BI PR 1 assignment of Red & White Skill Education.

---

## ⭐ Project Summary

| | |
|---|---|
| **Project** | Power BI PR 1 |
| **Author** | Shyam Gor |
| **Tool** | Power BI Desktop |
| **Dataset** | Superstore Sales (Kaggle) |
| **Pages** | 2 |
| **Tasks** | 13 |
| **Topics** | Power Query • KPI Cards • Bar Charts • Slicers • Filters • Theme • Cross-Filtering |
| **Video** | [Watch on Google Drive](https://drive.google.com/file/d/1hnwAaA14a8rO-_iERvm6Rn5d1OfS7lpn/view?usp=sharing) |

*Thank you for reviewing my project.*