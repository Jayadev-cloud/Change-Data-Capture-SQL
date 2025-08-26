# Change-Data-Capture-SQL
This project demonstrates how to implement Change Data Capture (CDC) in SQL Server with a real-time retail scenario.
Change Data Capture (CDC) in SQL Server

📌 Project Overview

CDC is a feature that allows tracking of all changes (inserts, updates, deletes) made to database tables. This is useful for auditing, replication, ETL pipelines, and historical data analysis.

In this example, a Retail Company manages a database of customer orders. The Orders table is enabled for CDC, and every change to the data is captured and logged.

⚙️ How It Works

Create Database & Orders Table

A new database and an Orders table are created to store customer orders.

Enable CDC

First enable CDC at the database level, then enable it for the Orders table.

Insert Operations

When new records are inserted, CDC logs them with __$operation = 2.

Update Operations

CDC captures both the before (__$operation = 3) and after (__$operation = 4) states of a record.

Delete Operations

Deleted records are logged with __$operation = 1, including the values before deletion.

Disable CDC

Finally, CDC can be disabled at the table and database level when no longer needed.

🛠️ Key Features

Tracks all changes (insert, update, delete) in real time.

Provides a complete history of data modifications.

Helps with:

Auditing (who changed what)

ETL / Data Warehousing (incremental loads)

Replication

Historical analysis (restore previous states)

Ensures data integrity and allows reconstruction of past states.
