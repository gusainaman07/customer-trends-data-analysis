# Customer Behavior Data Analysis Project

A comprehensive end-to-end data analytics portfolio project demonstrating the complete workflow from raw data to actionable business insights.

## 📋 Project Overview

This project simulates a real-world corporate data analytics workflow by:

- **Data Preparation & EDA** (Python): Clean, explore, and transform raw customer shopping data
- **Data Analysis** (SQL): Query a relational database to extract meaningful business insights
- **Visualization & Dashboards** (Power BI): Create interactive dashboards for stakeholder decision-making
- **Business Reporting**: Generate comprehensive reports and recommendations

**Tech Stack**: Python (Pandas, NumPy) | SQL | Power BI | Jupyter Notebook

---

## 📁 Project Structure

```
customer-trends-data-analysis-SQL-Python-PowerBI/
├── customer_shopping_behavior.csv          # Raw data file
├── Customer_Shopping_Behavior_Analysis.ipynb  # Python EDA & data preparation
├── customer_behavior_sql_queries.sql       # SQL queries for analysis
├── README.md                       
                             
```

---


## 📊 How to Run This Project

### Step 1: Explore Data with Python (Jupyter Notebook)

1. Open the Jupyter notebook:

   ```bash
   jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
   ```

2. The notebook contains:
   - Data import and initial exploration
   - Data cleaning and transformation
   - Feature engineering (age groups, purchase frequency)
   - Missing value handling
   - SQL database connection setup

3. Run all cells sequentially to prepare the data

### Step 2: Load Data into SQL Database

1. **Create a SQL Database**

   ```sql
   CREATE DATABASE customer_behavior_db;
   ```

2. **Configure Database Connection** in the notebook:
   - Update connection parameters (host, user, password, database name)
   - Run the database loading cells

3. **Verify Data Transfer**
   ```sql
   SELECT COUNT(*) FROM customer_shopping_behavior;
   ```

### Step 3: Run SQL Queries

1. Open `customer_behavior_sql_queries.sql` in your SQL client
2. Execute queries to analyze:
   - Customer segments and behavior patterns
   - Purchase trends and loyalty metrics
   - Category performance and seasonal trends
   - Customer lifetime value analysis

Example queries included:

- Top customers by purchase amount
- Category-wise sales distribution
- Customer retention and repeat purchase rates
- Average order value by age group

### Step 4: Create Power BI Dashboard (Optional)

1. Open Power BI Desktop
2. Create a new report
3. Connect to your SQL database
4. Create visualizations:
   - Sales trends over time
   - Customer demographic analysis
   - Purchase frequency heatmaps
   - Category performance charts

### Step 5: Generate Reports & Presentations

1. Document key findings and insights
2. Create business recommendations based on analysis
3. Build presentation deck for stakeholders

---

## 📌 Key Features

✅ **Complete Data Pipeline**: Raw data → Insights  
✅ **Production-Ready SQL Queries**: Real business questions      answered  
✅ **Interactive Visualizations**: Power BI dashboards  
✅ **Professional Documentation**: Clear project structure  
✅ **Portfolio-Ready**: Showcase in interviews and LinkedIn

---

## 📊 Data Overview

**Dataset**: Customer Shopping Behavior  
**Records**: ~3,900 customer transactions  
**Key Columns**:

- Customer ID, Age, Gender
- Category (Clothing, Electronics, Home, Beauty)
- Purchase Amount (USD)
- Purchase Frequency, Review Rating
- Season, Subscription Status

---

## 🔍 Example Workflow

```python
# Python
df = pd.read_csv('customer_shopping_behavior.csv')
# Clean, transform, explore data
# Load into SQL database

-- SQL
SELECT category, COUNT(*) as total_purchases, AVG(purchase_amount) as avg_spend
FROM customer_shopping_behavior
GROUP BY category
ORDER BY avg_spend DESC;

# Power BI
# Create visual dashboard with above insights
```

---

## 🛠️ Troubleshooting

| Issue                        | Solution                                                 |
| ---------------------------- | -------------------------------------------------------- |
| Jupyter notebook won't start | Run `pip install jupyter` and ensure Python is in PATH   |
| SQL connection error         | Verify database credentials and ensure server is running |
| Missing dependencies         | Run `pip install -r requirements.txt`                    |
| Power BI import fails        | Check SQL server firewall settings and network access    |

---


## 👨‍💻 About This Project

Created as a professional data analytics portfolio project demonstrating real-world skills:

- Data wrangling and cleaning
- SQL query optimization
- Business intelligence and visualization
- Insight generation and reporting



---

