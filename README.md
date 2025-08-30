# Superstore Retail — Power BI Case Study  

## Project Highlights  
- Developed an **end-to-end BI solution** in **Power BI** for a Superstore retail chain.  
- Processed and transformed raw Excel sales data into a structured **star schema**.  
- Applied **data cleaning & transformation in Power Query** (auto-generated M code).  
- Built **interactive dashboards** to analyze customers, products, sales performance, and delivery efficiency.  
- Delivered a **summary report with actionable recommendations** for business growth.  

---

## Overview  
A **Superstore retail business** is a large, multi-department store that sells groceries, electronics, home goods, clothing, and more. These stores are one-stop shops for customers and usually part of larger retail chains.  

The **store manager** needed a clear view of sales, customer behavior, product performance, and delivery operations. Using the provided dataset (2014–2018), this project built interactive Power BI dashboards and reports to enable **data-driven decision making**.  

---

## Objectives  
- Extract, clean, and prepare raw Excel data using Power Query.  
- Build a **star schema** with Orders fact table and related dimension tables.  
- Standardize ship modes, split addresses, and enforce data integrity.  
- Develop Power BI dashboards to analyze:  
  - Sales trends & YoY growth  
  - Customer loyalty & segmentation  
  - Product category & sub-category performance  
  - Regional performance & discount strategies  
  - Delivery efficiency by shipment type  

---

## Data  

### Dataset Description  
The dataset represents **Superstore Orders** from 2014–2018, including sales, customers, products, and shipping details.  

**Columns include:**  
- **Order Information**: Order ID, Order Date, Ship Date, Ship Mode  
- **Customer Information**: Customer ID, Customer Name, Segment  
- **Location**: Address (split into City, State, Country, Postal Code), Region  
- **Product Information**: Product ID, Category, Sub-Category, Product Name  
- **Transaction Details**: Quantity, Discount, Buy Price, Price per Item  

### Data Preparation  
- Raw Excel file contained blank rows, inconsistent types, and combined fields.  
- Applied **Power Query transformations** to:  
  - Remove empty rows/columns  
  - Change data types (dates, integers, decimals)  
  - Split Address into City, State, Country, Postal Code  
  - Standardize Ship Mode values  
  - Create dimension tables (Customers, Products, OrderDetails)  
  - Ensure referential integrity  

---

## Data & Model  

**Data Model (Star Schema):**  
- **Fact Table**: Orders  
- **Dimension Tables**: Customers, Products, OrderDetails, Date  
- **Measures Table**: Centralized DAX calculations  

**Preview**

![Data_Model](/superstore-retail-powerbi-case-study/images/data-model.PNG)

---

## Tools & Technologies  
- **Power BI Desktop** (data modeling, DAX, dashboarding)  
- **Power Query** (data cleaning & transformation, M code auto-generated)  
- **Excel/CSV** (raw dataset source)  

---

## Methodology  
1. **Data Cleaning & Transformation (Power Query)**  
   - Removed blank rows/columns, standardized data types.  
   - Split Address into City, State, Country, Postal Code.  
   - Standardized Ship Mode values.  
   - Built dimension tables (Customers, Products, OrderDetails).  
   - Removed duplicates, ensured referential integrity.  

2. **Data Modeling**  
   - Designed a **star schema** with one fact and multiple dimensions.  
   - Established one-to-many relationships.  
   - Added Date table for time intelligence (YoY, MoM analysis).  

3. **Dashboard Development**  
   - Created **Customer Insights**, **Product Insights**, and **Sales Insights** dashboards.  
   - Used slicers, drill-downs, hierarchies, and KPIs for flexible analysis.  

---

## Metrics & KPIs  
- **Total Sales**: $2.62M  
- **Total Orders**: 5,009  
- **Quantity Sold**: 38,000 units  
- **Profit Margin**: 13.62%  
- **Average Order Value**: $520  
- **Repeat Customers**: 788 / 793 (~99.4%)  
- **Average Orders per Customer**: 6  
- **Shipping Performance**: Avg. 4 days  

---

## Key Insights  
1. **Customer Loyalty** → ~99% repeat customers show strong retention.  
2. **Regional Trends** →  
   - West = highest sales & largest customer base.  
   - South = lowest sales → untapped market potential.  
   - Central = highest discounts but weak returns → inefficient promotions.  
3. **Segments** → Consumers = 50% sales; Corporate = scalable B2B; Home Office = weakest.  
4. **Product Categories** →  
   - Office Supplies = highest volume.  
   - Technology = high-value but lower volume.  
   - Furniture = moderate, growth opportunity.  
5. **Order Behavior** → 67% orders on weekdays (corporate-driven). Weekends underperform → potential for consumer-focused offers.  
6. **Trend Analysis** → Sales grew till 2017, dropped in 2018 → requires strategic intervention.  

---

## Recommendations  
- **Regional**: Target marketing in South (expand market) and Central (optimize discounting).  
- **Customer**: Create weekend promotions for B2C (Consumers & Home Office).  
- **Product**: Market Technology more aggressively, reposition Furniture.  
- **Corporate**: Offer B2B bundles (Office Supplies + Technology).  
- **Operations**: Reduce average delivery <4 days to improve satisfaction.  

---

## Deliverables  
- Power BI Dashboards (.pbix):  
  - Customer Insights  
  - Product Insights  
  - Sales Insights  
- Data Model Image (.png)  
- Transformation Steps (Power Query auto-generated M code)  
- Summary Report (.docx)  
- Metadata (DAX measures, schema, hierarchies)  

---

## Dashboard Preview  

### Customer Insights  

![Customer_Insights](/superstore-retail-powerbi-case-study/images/customer-insights.jpg) 

### Product Insights

![Product_Insights](/superstore-retail-powerbi-case-study/images/product-insights.jpg)  

### Sales Insights  

![Sales_Insights](/superstore-retail-powerbi-case-study/images/sales-insights.jpg)  

---

## Metadata & Calculations  

### Tables  
- **Fact**: Orders  
- **Dimensions**: Customers, Products, OrderDetails, Date  

### Relationships  
- One-to-many links between dimensions and Orders.  
- Date table linked for YoY and MoM analysis.  
- Hierarchies for Category, Country, and Date.  

## How to Run the Project

1. Clone or download this repository.  
2. Open **Superstore_Sales.pbix** in Power BI Desktop.  
3. Place the dataset (**Superstore_Data.xlsm** / **.csv**) in the `/data` folder.  
4. Refresh to apply Power Query steps and load dashboards.  

---

## Learnings

- Understood the end-to-end BI lifecycle: **raw data → ETL → model → dashboards → insights → recommendations**.  
- Gained expertise in **Power Query, DAX, and star schema modeling**.  
- Strengthened skills in **business storytelling with data**.  

---

## Author

**Ritik Kaithwar**
