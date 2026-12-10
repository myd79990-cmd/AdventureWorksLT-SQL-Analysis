# AdventureWorksLT2022 SQL Data Analysis (SQL Server & Jupyter Notebook)

This repository contains exploratory and analytical SQL Server queries executed inside a **Jupyter Notebook** environment using `ipython-sql` and `pyodbc` on the **AdventureWorksLT2022** sample relational database.

## Project Overview
The project analyzes sales order records, product pricing tiers, and customer/order attributes in the `SalesLT` schema to examine pricing distributions, string lengths, join relationships, and cross-tabulated summaries.

## Tools & Environment
* **Database:** Microsoft SQL Server (`SQLEXPRESS02` — `AdventureWorksLT2022`)
* **Notebook Environment:** Jupyter Notebook
* **Key Python / SQL Libraries:** `ipython-sql`, `pyodbc`, `SQLAlchemy`

## Key SQL Queries & Techniques Covered
* **Data Exploration & Filtering:** `SELECT TOP`, filtering conditions (`WHERE`), and text length checks using `LEN()`.
* **Conditional Categorization:** `CASE WHEN` statements to classify items into pricing levels (`Low`, `Medium`, `Expensive`).
* **Relational Joins:** Combining related tables using `INNER JOIN` following standard SQL practices.
* **Cross-Tabulation (`PIVOT`):** Summarizing categorical price metrics across structured columns.
