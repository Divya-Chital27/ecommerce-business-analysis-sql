<div align="center">

<!-- Animated waving header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=E-Commerce%20Business%20Analysis&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Turning%20100K%20raw%20orders%20into%20business%20insights%20with%20SQL&descSize=16&descAlignY=60" width="100%" alt="header"/>

<!-- Typing animation -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=700&lines=🛒+100%2C000%2B+Orders+Analysed;💰+Revenue+%7C+👥+Customers+%7C+🚚+Delivery+%7C+💳+Payments;🐘+Powered+by+PostgreSQL;📊+From+Raw+Data+→+Real+Decisions" alt="Typing SVG" />
</a>

<br/>

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analysis-orange?style=for-the-badge&logo=databricks&logoColor=white)
![pgAdmin](https://img.shields.io/badge/pgAdmin_4-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Olist_Brazil-00C853?style=for-the-badge&logo=kaggle&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Progress-yellow?style=for-the-badge)

</div>

---

## 🚀 Project Overview

> *"Data is only useful when it answers a question."* 💡

This project dives into a **Brazilian e-commerce dataset** using **PostgreSQL** to uncover:

| 🔍 Focus Area | ❓ Question Answered |
|---|---|
| 💰 **Revenue** | How much are we earning, and when? |
| 👥 **Customers** | Who spends the most? Who comes back? |
| 📦 **Products** | Which categories drive the business? |
| 🚚 **Delivery** | How fast, and how often late? |
| 💳 **Payments** | How do customers prefer to pay? |

The goal: **transform raw transactional data into clear, decision-ready insights** using nothing but SQL. 🧠⚡

---

## 📂 Dataset

🔗 **Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

📊 **~100,000 orders** with customers, products, payments, sellers, reviews and delivery details.

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=postgres,git,github&theme=dark" alt="tech stack"/>

</div>

- 🐘 **PostgreSQL**: database engine
- 🖥️ **pgAdmin 4**: query & database management
- 📝 **SQL**: analysis language

---

## 🗄️ Database Tables

```text
🧑 customers      →  who bought
🧾 orders         →  what happened
🛍️ order_items    →  what was in each order
📦 products       →  product & category details
💳 payments       →  how it was paid
⭐ reviews        →  how customers felt
🏪 sellers        →  who sold it
```

---

## 🔬 Business Analysis Performed

<details open>
<summary><b>💰 1. Sales & Revenue Analysis</b></summary>

- 💵 Total revenue calculation
- 🧮 Average Order Value (AOV)
- 📈 Monthly revenue trends
- 🏷️ Revenue by product category

</details>

<details open>
<summary><b>👥 2. Customer Analysis</b></summary>

- 🥇 Top spending customers
- 🔁 Repeat customer analysis
- 🎯 Customer spending segmentation

</details>

<details open>
<summary><b>🚚 3. Operational Analysis</b></summary>

- 📋 Order status distribution
- ❌ Order cancellation rate
- ⏱️ Average delivery time
- 🐢 Late delivery analysis

</details>

<details open>
<summary><b>💳 4. Payment Analysis</b></summary>

- 💸 Revenue by payment method
- 🥧 Order distribution by payment type

</details>

---

## 🧰 SQL Skills Showcased

| Skill | Used For |
|---|---|
| `SELECT` `WHERE` `GROUP BY` `ORDER BY` | 🧱 Core querying |
| `SUM` `AVG` `COUNT` | 📐 Aggregations |
| `INNER JOIN` | 🔗 Combining tables |
| `CTEs` | 🧩 Readable, modular queries |
| `CASE WHEN` | 🎯 Segmentation logic |
| Subqueries | 🔍 Nested analysis |
| Date & time functions | 📅 Trends & delivery times |
| `RANK()` `LAG()` | 🪟 Window functions |
| Data quality checks | ✅ Trustworthy results |

---

## 🏆 Key Findings

> ⏳ *To be updated after executing and validating the analysis queries.*

| 📌 Metric | 📊 Result |
|---|---|
| 💰 Total Revenue | _coming soon_ |
| 🧮 Average Order Value | _coming soon_ |
| 🔁 Repeat Customer Rate | _coming soon_ |
| ❌ Cancellation Rate | _coming soon_ |
| ⏱️ Avg. Delivery Time | _coming soon_ |
| 🐢 Late Delivery Rate | _coming soon_ |

---

## 💡 Business Recommendations

> 🧭 *To be added based on the verified findings.*

---

## 📁 Project Structure

```text
ecommerce-business-analysis/
│
├── 📄 README.md
├── 🗒️ ecommerce_analysis.sql
└── 📂 dataset/
    └── (⬇️ Download dataset separately from Kaggle)
```

---

## ⚙️ How to Run

```bash
# 1️⃣ Clone the repo
git clone https://github.com/<your-username>/ecommerce-business-analysis.git

# 2️⃣ Download the dataset from Kaggle into /dataset

# 3️⃣ Create the database & import the CSVs in pgAdmin 4

# 4️⃣ Run ecommerce_analysis.sql and explore! 🎉
```

---

## ⚠️ Disclaimer

This is an **independent portfolio project** using publicly available Olist e-commerce data. It is **not affiliated with or based on the internal data of Zepto or any other company.**

---

<div align="center">

### ⭐ If you found this useful, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=120&section=footer&animation=fadeIn" width="100%" alt="footer"/>

</div>
