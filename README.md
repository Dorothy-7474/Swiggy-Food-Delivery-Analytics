# 🍔 Swiggy Food Delivery Analytics Dashboard | Power BI

## 📌 Project Overview

This project focuses on analyzing Swiggy-style food delivery data using **Microsoft Power BI** to understand order trends, revenue performance, customer behaviour, restaurant performance, and delivery operations.

The objective is to transform raw datasets into meaningful business insights through interactive dashboards, data modeling, DAX calculations, and visualizations.

The analysis helps identify customer preferences, high-demand cities, popular cuisines, peak ordering periods, delivery inefficiencies, and opportunities for improving overall business performance.

**Note:** This project uses synthetic, realistic-style data for analytical and educational purposes. It is not actual proprietary Swiggy business data.

---

## 🎯 Business Objectives

- Analyze order demand and revenue performance across different cities.
- Identify popular cuisines and peak meal-time ordering patterns.
- Understand customer demographics and purchasing behaviour.
- Evaluate restaurant performance and customer ratings.
- Monitor delivery time, on-time delivery percentage, and cancellation rates.
- Analyze the impact of discounts, payment methods, and Swiggy One membership.
- Generate actionable business recommendations to improve operational efficiency and customer satisfaction.

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Calculated columns and measures.
- **CSV** – Dataset storage and data import.
- **Data Modeling** – Relationships between fact and dimension tables.

---

## 📂 Dataset Description

The project uses three interconnected CSV datasets containing synthetic food delivery information.

| Dataset | Records | Description |
|---|---:|---|
| Swiggy_Orders.csv | 10,000 | Order transactions and delivery information |
| Swiggy_Customers.csv | 2,000 | Customer demographics and membership details |
| Swiggy_Restaurants.csv | 300 | Restaurant information, cuisine, and ratings |

### 1. Orders Dataset (Fact Table)

Contains transactional information such as:

- Order ID, Order Date, and Order Time
- Customer ID and Restaurant ID
- City and Items Count
- Order Value, Discount Amount, and Delivery Fee
- Payment Mode
- Delivery Distance, Preparation Time, and Delivery Time
- Order Status and Cancellation Reason
- Customer Rating

### 2. Customers Dataset (Dimension Table)

Contains customer-related information:

- Customer ID
- Gender and Age
- City
- Signup Date
- Swiggy One Membership Status

### 3. Restaurants Dataset (Dimension Table)

Contains restaurant-related information:

- Restaurant ID and Restaurant Name
- Cuisine
- City
- Price Range
- Restaurant Rating
- Cloud Kitchen Status

### Data Model

The project follows a simple star-schema-inspired structure:

- Orders (Fact Table) → Customers (Dimension Table)
- Orders (Fact Table) → Restaurants (Dimension Table)

The relationships are established using CustomerID and RestaurantID.

---

## 📊 Dashboard Overview

The Power BI report consists of three interactive dashboard pages.

### 1. Orders & Revenue Overview

This dashboard provides an overview of overall business performance and ordering trends.

**Key Performance Indicators (KPIs):**
- Total Orders
- Gross Merchandise Value (GMV)
- Average Order Value (AOV)
- Cancellation Rate

**Visualizations:**
- Monthly Order Trends
- Orders by City
- Orders by Meal Slot
- Payment Mode Distribution
- Top Cuisines
- Order Status Distribution

**Purpose:** To identify revenue trends, high-performing cities, popular cuisines, and customer ordering preferences.

### 2. Customers & Restaurants

This dashboard focuses on customer demographics, membership behaviour, and restaurant performance.

**Key Performance Indicators (KPIs):**
- Unique Customers
- Repeat Customer Percentage
- Swiggy One Orders
- Average Customer Rating

**Visualizations:**
- Orders by Age Group
- Customer Distribution by Gender
- Average Order Value by Swiggy One Membership
- Weekday vs Weekend Ordering Trends
- Average Order Value by Restaurant Price Range
- Cloud Kitchen Rating Analysis

**Purpose:** To understand customer behaviour, purchasing patterns, membership performance, and restaurant preferences.

### 3. Delivery & Operations

This dashboard evaluates delivery efficiency and operational performance.

**Key Performance Indicators (KPIs):**
- Average Delivery Time
- On-Time Delivery Percentage
- Cancellation Rate
- Discount Percentage

**Visualizations:**
- Average Delivery Time by City
- Cancellation Reasons
- Delivery Time by Distance Band
- Cancellation Rate by Meal Slot
- Customer Rating: On-Time vs Delayed Orders
- Discount Percentage by City

**Purpose:** To identify delivery bottlenecks, understand cancellation patterns, and evaluate the relationship between delivery performance and customer satisfaction.

---

## 🧮 DAX Calculations

DAX was used to create calculated columns and measures for business analysis.

### Important Calculated Columns

**1. Net Amount**
```dax
Net Amount =
Orders[OrderValue]
- Orders[DiscountAmount]
+ Orders[DeliveryFee]
```

**2. Order Hour**
```dax
Order Hour =
VALUE(LEFT(Orders[OrderTime], 2))
```

**3. Meal Slot**
```dax
Meal Slot =
SWITCH(
    TRUE(),
    [Order Hour] < 6, "Late Night",
    [Order Hour] < 11, "Breakfast",
    [Order Hour] < 16, "Lunch",
    [Order Hour] < 19, "Snacks",
    "Dinner"
)
```

**4. Cancelled Flag**
```dax
Cancelled Flag =
IF(Orders[OrderStatus] = "Cancelled", 1, 0)
```

**5. On-Time Flag**
```dax
On Time Flag =
IF(Orders[DeliveryTimeMin] <= 45, 1, 0)
```

### Important DAX Measures

**Total Orders**
```dax
Total Orders =
COUNTROWS(Orders)
```

**Gross Merchandise Value (GMV)**
```dax
GMV =
SUM(Orders[OrderValue])
```

**Net Revenue**
```dax
Net Revenue =
SUM(Orders[Net Amount])
```

**Average Order Value**
```dax
AOV =
DIVIDE([GMV], [Total Orders])
```

**Cancellation Rate**
```dax
Cancel Rate % =
DIVIDE(
    SUM(Orders[Cancelled Flag]),
    [Total Orders]
)
```

**Average Delivery Time**
```dax
Avg Delivery Time =
AVERAGE(Orders[DeliveryTimeMin])
```

**On-Time Delivery Percentage**
```dax
On-Time % =
DIVIDE(
    SUM(Orders[On Time Flag]),
    [Delivered Orders]
)
```

---

## 🔍 Key Business Insights

The following insights were identified from the dashboard analysis:

1. **Overall Performance:** The dataset contains 10,000 orders, generating a GMV of approximately ₹5.23 million with an average order value of ₹523.

2. **City Performance:** Bengaluru contributes the highest order volume, accounting for approximately 22.4% of total orders.

3. **Peak Ordering Period:** Dinner is the busiest meal slot, contributing approximately 41% of total orders.

4. **Cuisine Preference:** North Indian cuisine has the highest order volume, followed by Chinese cuisine.

5. **Weekend Demand:** Average daily orders are higher on weekends (34.6) compared to weekdays (26.1).

6. **Cancellation Analysis:** The overall cancellation rate is 3.4%, with restaurant delays being the leading cancellation reason.

7. **Delivery Performance:** Average delivery time is approximately 39 minutes, while 74.7% of deliveries are completed within 45 minutes.

8. **Customer Satisfaction:** On-time deliveries receive an average rating of 4.5, compared to 3.4 for delayed deliveries.

9. **Membership Analysis:** Swiggy One members have a slightly higher average order value (₹532) compared to non-members (₹520).

10. **Payment Preference:** UPI is the most frequently used payment method, accounting for approximately 47% of orders.

---

## 💡 Business Recommendations

Based on the findings, the following recommendations can help improve business performance:

- **Improve Delivery Efficiency:** Increase delivery partner availability during peak meal slots and in high-demand cities.
- **Reduce Restaurant Delays:** Work with restaurants to improve food preparation and order handover times.
- **Optimize Membership Benefits:** Review Swiggy One membership benefits to encourage more frequent ordering and improve customer retention.
- **Targeted Marketing:** Focus promotional campaigns on weekends and popular cuisines rather than offering blanket discounts.
- **Improve Customer Experience:** Prioritize on-time delivery because delayed orders are associated with lower customer ratings.
- **Monitor Business Performance:** Track key performance indicators regularly through interactive dashboards.

---

## 📈 Key Skills Demonstrated

- Data Cleaning and Transformation
- Data Modeling and Relationships
- Power BI Dashboard Development
- DAX Measures and Calculated Columns
- KPI Development
- Exploratory Data Analysis
- Business Intelligence and Reporting
- Data Visualization
- Business Insights and Recommendations

---

## 📁 Project Structure

```text
Swiggy-Food-Delivery-Analytics-PowerBI/
│
├── Swiggy Dashboard.pbix
│
├── Swiggy_Orders.csv
│
├── Swiggy_Customers.csv
│
├── Swiggy_Restaurants.csv
│
├── Swiggy_PowerBI_Project.pptx
│
└── README.md
```

---

## 🚀 How to Use This Project

1. Clone or download this GitHub repository.
2. Install Microsoft Power BI Desktop.
3. Open `Swiggy Dashboard.pbix`.
4. If prompted, update the CSV data source paths to the downloaded dataset files.
5. Refresh the data in Power BI.
6. Explore the three interactive dashboard pages using the available slicers and visualizations.

---

## 📝 Conclusion

This project demonstrates how Power BI can transform raw food delivery data into meaningful business intelligence.

Through interactive dashboards, DAX calculations, and data visualization, the analysis provides insights into order trends, revenue, customer behaviour, restaurant performance, and delivery operations.

The findings can help businesses make data-driven decisions, optimize delivery operations, improve customer satisfaction, and develop more effective marketing strategies.

**Developed as a Data Analytics / Business Intelligence Project using Microsoft Power BI.**
