# Data Analytics Portfolio (Yandex Practicum)

Projects from the Yandex Practicum Data Analyst program. Tools: Python (Pandas, NumPy, scikit-learn), SQL (PostgreSQL), Matplotlib, Seaborn, Plotly, Folium, Jupyter Notebook.

## Featured projects

### 1. SQL analysis of a book-reading app database
[sql_final_kashkovskiy_54.ipynb](sql_final_kashkovskiy_54.ipynb)

- **Task:** analyse the database of a book-reading app: new books, ratings, reviews, authors and publishers.
- **Methods:** PostgreSQL queries (JOIN, GROUP BY, HAVING, subqueries) run from Python with SQLAlchemy and Pandas.
- **Results:** 819 books were published after 1 January 2000; the author with the highest average rating (books with 50+ ratings) is J.K. Rowling/Mary GrandPre; users with more than 50 ratings write 24 reviews on average.

### 2. Bank customer churn
[bank_churn_ml.ipynb](bank_churn_ml.ipynb) and the full research in [bank_churn_research_ml.ipynb](bank_churn_research_ml.ipynb)

- **Task:** find the features that drive customer churn at a bank (10,000 customers, 12 columns).
- **Methods:** correlation analysis; logistic regression, decision tree, random forest and gradient boosting compared by accuracy, precision, recall, F1 and ROC-AUC.
- **Results:** random forest performed best (ROC-AUC 0.87, precision 0.75, recall 0.46); the most important features are balance, credit score, estimated salary, age and number of products.

## More projects

- [Credit scoring](credit_score.ipynb): data cleaning (missing values, anomalies, duplicates), income and loan purpose categories, and analysis of how client features relate to loan repayment. Tools: Pandas, Matplotlib.
- [A/B test](ab_test_shop.ipynb): checking the correctness of an A/B test, adjusting it, and building an event funnel. Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly.
- [Market research for coffee shops](geotagged%20data%20analysis%20.ipynb): finding opportunities to open a coffee shop in Moscow using geotagged data from Yandex Maps. Tools: Folium, Pandas, JSON, Plotly.
- [Moscow places](moscow_places_checked.ipynb), [game shop analytics](game_shop_analitycs.ipynb), [mobile plans analytics](mobile_plans_analytics.ipynb), [streaming service](kashkovskiy_51_strimchik.ipynb), [Procrastinate Pro+ marketing](Kashkovskiy_52_Procrastinate%20Pro%2B_v2.ipynb), [dynamic analysis](dynamic%20analysis.ipynb), [cohort heatmap](kohort%20plot%28%29%20heatmap%28%29.ipynb), [retention rate](retention%20rate%20div%28%29.ipynb).
