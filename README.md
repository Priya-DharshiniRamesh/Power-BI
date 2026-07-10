# 📊 Sales Performance Dashboard – Power BI Project

An interactive **Power BI dashboard** that analyzes sales, profit, and customer performance across regions, product categories, segments, and sales teams. Built to turn raw transactional sales data into actionable business insights.

This is my first end-to-end data analytics project — from raw data to a fully interactive dashboard.

---

## 🗂️ Dataset

The project uses **`Sales_Data_10K.xlsx`**, a 10,000-row sales transactions dataset with supporting lookup tables.

📥 **Dataset link:** [Sales_Data_10K.xlsx](https://github.com/bibrilliancetamil/powerbi-sales-performance-dashboard/blob/main/Sales_Data_10K.xlsx)

### Tables & Schema

| Table | Description | Key Columns |
|---|---|---|
| `SalesData` | Core fact table of 10,006 sales transactions (Mar 2023 – Sep 2024) | OrderID, OrderDate, CustomerName, Product, Category, Quantity, SalesAmount, CostPrice, Profit, Region, Segment, Team, SalesExecutive |
| `Customers` | Customer master list | CustomerID, CustomerName, Region |
| `Products` | Product catalog | ProductID, ProductName, Category |
| `Segments` | Business segment lookup | SegmentID, SegmentName |
| `Teams` | Sales team lookup | TeamID, TeamName |
| `SalesExecutives` | Sales executive roster | SalesExecutiveID, SalesExecutiveName, Team |

**Coverage:**
- **Regions:** North, South, East, West, Central
- **Categories:** Electronics, Accessories, Furniture, Office Supplies
- **Segments:** Corporate, Wholesale, Retail, Online
- **Teams:** 10 sales teams (Team A–P)
- **Customers:** 500+ unique customers
- **Time period:** March 2023 – September 2024

---

## 📈 Dashboard Overview

The `.pbix` file contains **9 report pages**, each focused on a different angle of sales performance:

| Page | What it Shows |
|---|---|
| **Summary** | High-level KPIs (Total Sales, Quantity Sold, Total Orders, Total Customers, Repeat Customers %) with trend and category breakdown charts |
| **Sales Trend** | Sales trends over time, sliced by region, segment, team, and category |
| **Customer Summary** | Top/least selling products, top customers, and customer-level breakdowns |
| **Customer Orders** | Detailed, filterable order-level table |
| **Profit & Revenue Analysis** | Profit Margin %, Revenue per Customer, and revenue vs. profit trends |
| **Segment Analysis** | Performance comparison across business segments |
| **Profitability Analysis** | Profit distribution by category/region/team |
| **Profitability Analysis Table** | Detailed tabular breakdown of profitability metrics |

### Key Metrics (Measures) Used
- Total Sales
- Total Profit / Profit Margin %
- Total Orders / Total Quantity Sold
- Total Customers / Repeat Customers %
- Average Revenue per Customer
- Most / Least Selling Product
- Top Customer

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – data modeling, DAX measures, and dashboard visuals
- **Microsoft Excel** – source dataset
- **DAX (Data Analysis Expressions)** – for calculated KPIs and measures

---

## 🚀 How to Use

1. Clone or download this repository.
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open `Sales_Performance_Dashboard.pbix` in **Power BI Desktop** (free download from [Microsoft](https://powerbi.microsoft.com/desktop/)).
3. Explore the report pages using the tabs at the bottom and interact with the slicers to filter by region, segment, team, category, or date.

> If the data source path breaks after downloading, go to **Home → Transform Data → Data Source Settings** in Power BI and repoint it to your local copy of `Sales_Data_10K.xlsx`.

---

## 📁 Repository Structure

```
├── Sales_Performance_Dashboard.pbix   # Power BI report file
├── Sales_Data_10K.xlsx                # Source dataset
└── README.md                          # Project documentation
```

---

## 🔍 Key Insights (example takeaways)

- Sales performance and profit margins vary meaningfully across regions and segments, highlighting where the business is strongest.
- A small set of products/customers drive a disproportionate share of revenue (visible on the Customer Summary page).
- Team- and segment-level breakdowns make it easy to spot underperforming areas for follow-up.

*(Feel free to update this section with the specific insights you found most interesting once you review the dashboard.)*

---

## 👤 Author
📧 **Priya Dharshini R **\
✉️ srpriyadharshini16@gmail.com

---

## 📄 License

This project is open-sourced for learning and portfolio purposes. Feel free to explore, fork, and adapt it.


