# Task 15: Customer Segmentation using RFM Analysis (Python)

## 📌 Project Overview
This project focuses on **Customer Segmentation** using the **RFM (Recency, Frequency, Monetary) Analysis** technique.  
The goal is to segment customers based on their purchasing behavior and derive **actionable business insights** for targeted marketing strategies.

This task helps interns understand how data-driven segmentation supports business decision-making.

---

## 🧰 Tools & Technologies

### Primary Tool
- Google Colab

### Alternatives
- Jupyter Notebook
- Kaggle Notebook

### Libraries Used
- pandas
- numpy
- matplotlib / seaborn

---

## 📂 Dataset

You can use **any one** of the following datasets:
- Online Retail II E-Commerce Dataset
- Customer Segmentation Dataset

### Key Columns Required
- `InvoiceNo`
- `InvoiceDate`
- `CustomerID`
- `Quantity`
- `UnitPrice`

---

## 🔄 Step-by-Step Workflow

### 1️⃣ Load & Clean Data
- Load dataset using pandas
- Remove:
  - Null `CustomerID`
  - Cancelled orders (Invoice numbers starting with 'C')
- Ensure valid quantity and price values

---

### 2️⃣ Date Conversion
- Convert `InvoiceDate` column to datetime format
- Identify the **most recent transaction date**

---

### 3️⃣ Compute RFM Metrics

| Metric | Description |
|------|------------|
| Recency | Days since last purchase |
| Frequency | Number of invoices per customer |
| Monetary | Total spend per customer |

---

### 4️⃣ Create RFM Scores
- Use **quantile-based binning**
- Assign scores from 1 to 4 (or 1 to 5)
- Higher score = better customer value

---

### 5️⃣ Customer Segmentation
Based on RFM score combinations, assign labels such as:
- Champions
- Loyal Customers
- Potential Loyalists
- At Risk
- Lost Customers

---

### 6️⃣ Data Visualization
- Create a **bar chart** showing customer count per segment
- Helps understand distribution of customer types

---

### 7️⃣ Export Results
- Export final customer segmentation table to CSV

---

### 8️⃣ Business Actions
- Write **3 business actions per segment**
- Example:
  - Retention strategies
  - Loyalty programs
  - Re-engagement campaigns

---

## 📤 Deliverables

| File Name | Description |
|---------|------------|
| `task15_rfm.ipynb` | Complete RFM analysis notebook |
| `rfm_segments.csv` | Final customer segmentation data |
| `segment_actions.txt` | Business actions per segment |

---

## 🎯 Final Outcome
✅ Intern understands:
- Customer behavior analysis  
- RFM scoring logic  
- Business-driven segmentation  
- Marketing strategy alignment using data  

---

## 📌 Notes
- Ensure clean and well-commented code
- Use meaningful variable names
- Follow proper visualization labeling

---

Happy Analyzing! 🚀
