# 📊 BDA Coursework — Big Data & Business Analytics

Coursework by **Areef Rasool** (L1F23BSAI0049) covering distributed data processing with **PySpark**, real-time streaming with **Kafka**, retrieval-augmented clinical support, and **Power BI** reporting.

> Part of my portfolio: [areefrasool.github.io/AreefRasool](https://areefrasool.github.io/AreefRasool/)

---

## 📁 Repository map

| Folder | Focus | Stack |
|---|---|---|
| [`assignments/assignment-2-pyspark-ml`](assignments/assignment-2-pyspark-ml) | PySpark ML regression workflow on student performance data | PySpark MLlib |
| [`assignments/assignment-3-customer-behavior`](assignments/assignment-3-customer-behavior) | Customer behaviour analysis with Spark SQL and classification | PySpark, Spark SQL |
| [`assignments/assignment-4-retail-powerbi`](assignments/assignment-4-retail-powerbi) | Online Retail cleaning, sales analytics, and a Power BI dashboard | Pandas, scikit-learn, XGBoost, Power BI |
| [`capstone-sepsis-early-warning`](capstone-sepsis-early-warning) | Multi-week capstone: real-time sepsis early-warning and ICU monitoring | PySpark, Kafka, LangChain, FAISS, Flask |

---

## 🧪 Assignment highlights

### Assignment 2 — PySpark ML workflow
End-to-end ML pipeline on `StudentPerformanceFactors.csv`: schema inspection, missing-value handling, `StringIndexer` + `OneHotEncoder`, `VectorAssembler`, `StandardScaler`, and `LinearRegression` evaluation.

### Assignment 3 — Customer behaviour analysis
Loads `Mall_Customers.csv` into Spark, analyses income and spending with Spark SQL, then trains a logistic regression classifier. Includes the written report.

### Assignment 4 — Online Retail analytics + Power BI
Cleans the UCI Online Retail dataset (~540k transactions), engineers revenue and time features, runs exploratory analysis and XGBoost, and ships an interactive Power BI report (`online-retail-dashboard.pbix`).

---

## 🏥 Capstone — Real-Time Sepsis Early Warning & ICU Monitoring

A four-week project built on the **PhysioNet/Computing in Cardiology Challenge 2019** sepsis data.

| Week | What was built |
|---|---|
| **Week 1** | Data acquisition, PySpark preprocessing, Spark SQL exploration, visual EDA, feature engineering |
| **Week 2** | Simulated ICU event streaming with **Kafka**, consumed through **Spark Structured Streaming**, alert generation |
| **Week 3** | Rule-based sepsis risk scoring, **FAISS** vector store + **LangChain RAG** doctor queries, multi-agent clinical support design |
| **Week 4** | **Flask** dashboard and API routes, SQLite clinical store, final integration, report generation |

### Capstone deliverables

- 📓 [Final notebook](capstone-sepsis-early-warning/notebooks/capstone-final.ipynb)
- 📓 Weekly notebooks: [Week 1](capstone-sepsis-early-warning/notebooks/weekly/week-1-data-prep.ipynb) · [Week 2](capstone-sepsis-early-warning/notebooks/weekly/week-2-kafka-streaming.ipynb) · [Week 3](capstone-sepsis-early-warning/notebooks/weekly/week-3-risk-rag-agents.ipynb) · [Week 4](capstone-sepsis-early-warning/notebooks/weekly/week-4-flask-dashboard.ipynb)
- 📄 [Final report](capstone-sepsis-early-warning/reports/final-report.pdf)
- 📘 [User manual](capstone-sepsis-early-warning/reports/user-manual.pdf)
- 📝 [Project proposal](capstone-sepsis-early-warning/reports/project-proposal.docx)
- 🎞️ [Week 1 presentation](capstone-sepsis-early-warning/reports/week-1-presentation.pptx) · [Week 2 presentation](capstone-sepsis-early-warning/reports/week-2-presentation.pptx)

> The notebooks were developed in Google Colab. Some cells expect Colab-specific setup (Kafka download, ngrok, file uploads) and are kept in their original submitted form.

---

## 🚀 Running locally

```bash
pip install -r requirements.txt
jupyter lab
```

The capstone needs a Java runtime for Spark and (for Week 2) a local Kafka broker; the notebooks include the original setup cells.

---

## 👤 Author

**Areef Rasool** — AI/ML Engineer & Full-Stack Developer
[GitHub](https://github.com/AreefRasool) · [LinkedIn](https://www.linkedin.com/in/areefrasool/) · [Portfolio](https://areefrasool.github.io/AreefRasool/)
