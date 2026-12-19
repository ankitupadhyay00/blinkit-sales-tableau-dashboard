# Blinkit Sales Analysis Dashboard (Tableau)

An interactive Tableau dashboard that analyzes Blinkit grocery sales data across outlets, locations, and product categories to show what drives sales.

![Blinkit Dashboard](dashboard.png)

## 🎯 Objectives
- Track core KPIs: total sales, average rating, average item visibility, average sale per item, and total items sold
- Analyze how outlet establishment year, size, type, and location tier affect sales
- Identify top-performing item categories and best-selling items
- Compare sales by item fat content

## 📈 KPIs

| KPI | Value |
|---|---|
| Total Sales | 1,201,681 |
| Average Rating | 4 |
| Average Sale per Item | 141 |
| Total Items Sold | 8,523 |

## 🧩 Dashboard Components

| Visual | What it shows |
|---|---|
| Sales by Outlet Establishment Year | Line chart of sales trend, 2011 to 2022 |
| Sales by Outlet Size | Donut chart of Small, Medium, and High outlets |
| Sales by Outlet Type | Bar chart by outlet type (Grocery Store, Supermarket Types) and size |
| Outlet Location Tier | Sales across Tier 1, Tier 2, and Tier 3 |
| Sales by Item Type | Ranked bar chart of product categories |
| Sales by Item Fat Content | Donut chart of Low Fat vs Regular items |
| Top 10 Best Selling Items | Ranked bar chart by item ID |

## 💡 Key Insights
- **Medium outlets** generate the most sales (507,896), followed by Small (444,794) and High (248,992).
- **Tier 3** locations lead with 472,133, ahead of Tier 2 (393,151) and Tier 1 (336,398).
- **Supermarket Type1 (Small)** is the largest single outlet segment, at roughly 300K in sales.
- **Fruits & Vegetables**, **Snack Foods**, and **Household** are the top-selling item categories.
- **Low Fat** items (732,463) outsell **Regular** items (409,413).
- Outlets established in **2018** show a sales peak of 204,522, well above the ~130K seen in most other years.
- The best-selling item, **FDU12**, reached 2,371 in sales.

## 🗂️ Dataset
- **File:** `BlinkIT Grocery Data tableu.xlsx` (included in this repository)
- **Source:** [upgrad]
- **Rows:** 8,523
- **Key fields:** Item Type, Item Fat Content, Item Visibility, Outlet Establishment Year, Outlet Size, Outlet Location Type, Outlet Type, Sales, Rating

## 🛠️ Tools Used
- Tableau Desktop
- Microsoft Excel

## ▶️ How to Open
1. Clone or download this repository.
2. Open `blinkit tableu project 1 complete version.twbx` in Tableau Desktop or Tableau Public.
3. Use the dashboard filters to explore the data.

## 📁 Repository Structure
```text
├── BlinkIT Grocery Data tableu.xlsx
├── blinkit tableu project 1 complete version.twbx
├── dashboard.png
└── README.md
```

## 👤 Author
**[ANKIT UPADHYAY]
| [Email]- ankitupadh00@gmail.com