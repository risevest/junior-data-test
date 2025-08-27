# Junior Data Analyst Assessment

Welcome to the Rise Data Analyst take-home test! This assessment is designed to evaluate your fundamental data analysis skills, including SQL, Python, and communication.

You will find two files in this folder:
- `user_data.csv`: Contains basic user information.
- `transaction_data.csv`: Contains records of user transactions.

**Instructions:**

1.  **SQL Task:** Imagine you have a database containing the two datasets. Write SQL queries to answer the following business questions. Assume the table names are `users` and `transactions`. You can write your queries as plain text.

    * **Question 1:** Write a query to find the total number of unique users who made a transaction in the last 6 months.
    * **Question 2:** Write a query to calculate the average transaction amount for each user, but only for users who have made more than 5 transactions in total.

2.  **Python Task:** Using Python with the pandas library, perform an analysis on the provided CSV files.

    * **Question 1:** Load both CSV files into pandas DataFrames.
    * **Question 2:** Merge the two datasets on the `user_id` column.
    * **Question 3:** Identify the top 5 users by total transaction amount.
    * **Question 4:** Create a simple plot (e.g., a bar chart or histogram) using a plotting library like Matplotlib or Seaborn that visualizes the distribution of user ages.

3.  **Communication Task:** In a brief summary, describe the top 5 users you identified in the Python task. Explain who they are (e.g., by age, location) and what insights you can draw from their transaction behavior.

**Submission:**

Please submit a single document (PDF or Jupyter Notebook) containing the below to data@risevest.com:
- Your SQL queries.
- Your Python code and the resulting plot.
- Your written summary.
