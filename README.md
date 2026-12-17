<p align="center">
  <img src="banner.png" >
</p>

# Hello everyone! It's a pleasure to have you here.

The main objective of this portfolio is to demonstrate my hard skills in solving business challenges with Data Science and, more recently, AI Engineering: LLM systems built with retrieval, measured evaluation and observability. <br>

I am developing myself to execute all stages of a business solution, from understanding the business problem to serving the model or the LLM system in production.

## AI Engineering Projects:

### Customs Classification Assistant (RAG)
* **Business Problem:** When an imported product is declared under the wrong tariff code, customs can hold the shipment, and the importer pays storage, fines and the duty difference. Finding the right code means reading the tariff schedule and searching past customs rulings for similar products, which is slow.
* **Solution Strategy:** A RAG system over 256 US Customs rulings and the tariff schedule (LangChain, Postgres + pgvector, Claude Haiku 5.5, Langfuse), with held-out dev and test sets, a guard against evaluation leakage and paired statistical tests. Hybrid search with reranking, a tool-using agent and open-weight models were each measured against it and left out when they did not significantly improve it.
* **Business Result:** 78% correct at 6 digits on a held-out test set, against 42% for the LLM alone, at $0.0008 and 5 seconds per question, with every citation checked against the rulings actually retrieved. It runs as a FastAPI service on a read-only database role and as an MCP server. See the [**live demo**](https://almirgouvea.github.io/tariff-classification-rag/).
* **Project:** [**Tariff Classification RAG**](https://github.com/almirgouvea/tariff-classification-rag).

---
## Data Science Projects:

### Machine Learning Regression Project
* **Business Problem:** Drugstore managers request sales forecasts for the next six weeks. Looking for the root cause, the data scientist spoke with the CFO to get more details about the request. The CFO explained the need to set the budget for carrying out the drugstores' repairs. Through sales forecasting, the CFO can determine the percentage of money each drugstore can use to make repairs.<br>
* **Solution Strategy:** Through the application of the CRISP-DM methodology, it was followed 11 steps to determine the best machine learning model to forecast sales.
* **Business Result:** The solution aims to create a machine learning model that uses the drugstores' characteristics to forecast sales for the next 6 weeks. Information about the drugstore sales forecasting is shown on a [Telegram Bot](http://t.me/rossmann_app_bot).
* **Project:** [**Sales Forecast Drugstores**](https://github.com/almirgouvea/P003-Sales-Forecast-Drugstores).

### Data Engineering Project

* **Business Problem:** Two businessmen, named Eduardo and Marcelo, wanted to start an e-commerce company called Star Jeans to sell men's jeans pants. The data scientist is responsible for determining the raw materials, types, colors, and best price to sell jeans pants.
* **Solution Strategy:** Using a script, the data was collected, cleaned up, and insert it into a database.
* **Business Result:** Based on the business criteria, a script is running to collect data from the website for a period. After that, the results will be analyze.
* **Project:** [**Star Jeans E-commerce**](https://github.com/almirgouvea/P002-Data-Engineering-Project-E-commerce).

---
### The Crisp-DM Methodology

* **Business Problem:** A data science project must have a reliable and repeatable process to ensure easy follow-up and understanding by all teams. It is essential to know all the steps in the CRISP-DM methodology.
* **Solution Strategy:** I conducted research on the subject, summarized the topics, and presented the information in an understandable way without losing scientific rigor.
* **Business Result:** I developed an online jupyter-book that describes in detail all the steps of the [**Crisp-DM Methodology**](https://almirgouvea.github.io/The-Crisp-DM-Methodology)
* **Project:** [**The Crisp-DM Methodology**](https://github.com/almirgouvea/The-Crisp-DM-Methodology)

---
### Exploratory Data Analysis

* **Business Problem:** House Rocket's business model consists of purchasing and reselling properties through a digital platform. The data scientist is responsible for developing an online dashboard to help the CEO company overview properties available on House Rocket's portfolio and find the best business opportunities.
* **Solution:** I specified which properties are recommendable to purchase or not, considering region, median price, and season. I developed an online dashboard on the Heroku platform, making it easy for the CEO to perform data visualization, helping to choose the business decisions to get a high profit.
* **Business Result:** On the best option, the company must buy 11877 properties resulting in a US$1,420,125,681.90 profit. The profit with the business analysis of the real estate project will probably be 30% of invested value. The CEO can access an online [dashboard](https://p001-eda-real-estate.herokuapp.com/)
* **Project**: [**Exploratory Data Analysis**](https://github.com/almirgouvea/P001-Exploratory-Data-Analysis-House-Rocket)

---

### Curiosities about me:

Mid-Level Data Scientist at Total Express since 2022, where I built an LLM-powered document review pipeline now in production: 100+ business requirements documents evaluated, with results in 1 hour instead of about 4 for a manual review. Before that, 6 years supporting production systems at Stefanini, working in English with teams across North America, Europe, Australia and India.

I am now moving my career toward AI Engineering. Fluent in English, intermediate in Spanish.

* Master's degree in Rock Mechanics USP Polytechnic School.
* Major in Mathematics through University of Franca.
* Bachelor degree in Mining and Mining Engineering through Federal University of Alfenas.
* Bachelor degree in Science and Technology through Federal University of Alfenas

[![Almir's GitHub stats](https://github-readme-stats.vercel.app/api?username=almirgouvea)](https://github.com/anuraghazra/github-readme-stats)
