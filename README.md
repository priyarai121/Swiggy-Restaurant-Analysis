# Swiggy Restaurants SQL Data Analysis

## 📌 Project Overview
This project analyzes the Swiggy Restaurants Dataset, containing restaurant information collected from cities and sub-regions across India. The analysis is performed using SQL in SQLite to clean the data, explore restaurant trends, and answer business-oriented questions.

Swiggy is one of India's leading food-delivery platforms, with a large number of restaurants listed across the country. This project uses the dataset available on Kaggle to discover useful insights about restaurants, cuisines, ratings, costs, cities, and restaurant chains.

## 🎯 Objectives
The main objectives of this project are:
- Download and understand the Swiggy Restaurants dataset.
- Perform data preparation and cleaning using SQL.
- Standardize fields such as ratings and rating counts.
- Perform exploratory data analysis (EDA).
- Analyze restaurants by city, cuisine, rating, cost, and restaurant chain.
- Answer interesting business questions using SQL queries.
- Derive actionable insights from the dataset.

## 📊 Dataset
- **Dataset:** Swiggy Restaurants Dataset
- **Source:** Kaggle
- **Dataset URL:** [Swiggy Restaurants Dataset on Kaggle](https://www.kaggle.com/datasets/ashishjangra27/swiggy-restaurants-dataset)

**Important fields analyzed:**
- `name` – Restaurant name
- `city` – City/sub-region
- `cuisine` – Cuisine type
- `rating` – Restaurant rating
- `rating_count` – Number of ratings
- `cost` – Approximate cost for two people

## 🛠️ Tools & Technologies
- SQL
- SQLite
- DB Browser for SQLite
- Kaggle Dataset
- Git / GitHub

## 🔄 Analysis Process

### 1. Data Collection
The Swiggy Restaurants dataset was downloaded from Kaggle.

### 2. Data Cleaning
The dataset was cleaned and standardized before analysis. Examples include:
- Handling `NEW` and `--` values in the rating column.
- Converting ratings into numeric values.
- Removing commas and converting cost into numeric values.
- Converting `rating_count` into numeric values for comparison.

**Example:**
```sql
UPDATE swiggy
SET rating = CAST(rating AS DECIMAL(2,1))
WHERE rating NOT IN ('NEW', '--');
```

### 3. Exploratory Data Analysis
SQL aggregation functions such as `COUNT()`, `AVG()`, `GROUP BY`, `HAVING`, `ORDER BY`, and `LIMIT` were used to identify trends.

### 4. Business Insights
The cleaned data was used to answer questions related to:
- Restaurant distribution
- Cuisine popularity
- Restaurant chains
- Ratings
- Average cost
- Value for money
- High-rated restaurants

## ❓ Questions Answered
- What are the most popular cuisines served throughout the dataset?
- What are the top 5 most popular restaurant chains in India in terms of ratings given, considering restaurants with `rating_count >= 100`?
- Which restaurant chains have the maximum number of branches?
- What are the top 10 cities as per the number of restaurants listed?
- What are the top 5 most popular restaurant chains in India?
- Which city has the least expensive restaurants in terms of average cost?
- How many cities/sub-regions have Swiggy restaurants listed?
- Which city provides the best value for money based on high average rating and relatively low average cost?
- Which cuisines have the highest average rating?
- Which restaurants have a rating of at least 4.5 and more than 1,000 ratings?

## 🔎 Key SQL Results

### Q1. Top Cities by Number of Restaurants
The current SQL output shows:

| Rank | City | Restaurants |
|---|---|---|
| 1 | Bikaner | 850 |
| 2 | Indiranagar, Bangalore | 600 |
| 3 | Noida-1 | 545 |
| 4 | Koramangala, Bangalore | 482 |
| 5 | HSR, Bangalore | 445 |
| 6 | BTM, Bangalore | 434 |

**Observation:** Bikaner has the highest number of restaurants in the displayed results.

### Q2. Most Popular Cuisines
The current SQL output shows:

| Rank | Cuisine | Count |
|---|---|---|
| 1 | North Indian, Chinese | 2910 |
| 2 | Indian | 1931 |
| 3 | North Indian | 1870 |
| 4 | Indian, Chinese | 1826 |
| 5 | South Indian | 1644 |
| 6 | Chinese | 1273 |

**Observation:** North Indian, Chinese is the most frequently occurring cuisine category in the displayed results.

### Q3. Restaurant Chains with the Most Branches

| Rank | Restaurant Chain | Branches |
|---|---|---|
| 1 | Domino's Pizza | 409 |
| 2 | Pizza Hut | 316 |
| 3 | KFC | 306 |
| 4 | Kwality Walls Frozen Dessert and Ice Cream | 236 |
| 5 | Baskin Robbins | 228 |
| 6 | Subway | 223 |

**Observation:** Domino's Pizza has the maximum number of branches in the displayed SQL result.

### Q4. Cities with Highest Average Restaurant Rating
*Using `HAVING COUNT(*) > 50`:*

| Rank | City | Avg. Rating | Restaurants |
|---|---|---|---|
| 1 | Mylapore, Chennai | 4.23 | 94 |
| 2 | South Kolkata, Kolkata | 4.22 | 269 |
| 3 | Frazer Town, Bangalore | 4.22 | 82 |
| 4 | Adyar, Chennai | 4.22 | 226 |
| 5 | Mahalakshmi Malabar Hill, Mumbai | 4.21 | 106 |

**Observation:** Mylapore, Chennai has the highest average rating among the displayed qualifying cities.

### Q5. Average Cost for Two
The displayed results are sorted from highest to lowest average cost:

| Rank | City | Avg. Cost |
|---|---|---|
| 1 | Khan Market, Delhi | 624 |
| 2 | Fort Colaba, Mumbai | 527 |
| 3 | New DLF Phase 4, Gurgaon | 492 |
| 4 | Koregaon Park, Pune | 489 |
| 5 | Bandra West, Mumbai | 485 |
| 6 | Jubilee Hills, Hyderabad | 478 |

### Q6. Cuisines with Highest Average Rating
*For cuisines with more than 100 restaurants:*

| Rank | Cuisine | Avg. Rating | Restaurant Count |
|---|---|---|---|
| 1 | Ice Cream, Desserts | 4.36 | 1086 |
| 2 | Ice Cream | 4.32 | 501 |
| 3 | Desserts, Ice Cream | 4.26 | 584 |
| 4 | Sweets, Desserts | 4.25 | 146 |
| 5 | Healthy Food, Salads | 4.19 | 225 |
| 6 | Bakery, Beverages | 4.18 | 183 |

**Observation:** Ice Cream, Desserts has the highest average rating among the displayed qualifying cuisine categories.

### Q7. Restaurants with Rating ≥ 4.5 and More Than 1,000 Ratings
The executed query returned **0 rows**.
This means that, under the exact conditions used in the query, no restaurant in the current dataset satisfied both:
- Rating ≥ 4.5
- Rating count ≥ 1,000

### Q8. Best Value for Money
The query ranks cities using:
- High average restaurant rating
- Low average cost
- At least 30 restaurants in the city/sub-region

The top displayed result is:
**Mylapore, Chennai** — Average Rating: 4.23, Average Cost: 313

This makes Mylapore, Chennai the strongest value-for-money location in the displayed results.

## 💡 Project Insights
Based on the analysis and the project findings:
- **North Indian, Chinese** is the most common cuisine category in the current SQL output, with 2,910 restaurants.
- **Domino's Pizza** has the highest number of branches in the displayed results, with 409 branches.
- **Bikaner** has the highest number of restaurants in the displayed city results, with 850 restaurants.
- **Mylapore, Chennai** has the highest average rating among the displayed qualifying cities, at 4.23.
- **Ice Cream, Desserts** has the highest average cuisine rating among categories with more than 100 restaurants, at 4.36.
- **Mylapore, Chennai** provides the strongest displayed value-for-money result with an average rating of 4.23 and average cost of 313.
- No restaurant met the combined condition of rating ≥ 4.5 and rating count ≥ 1,000 in the executed Q7 query.

> **Note:** Some original project notes mention different values, such as 756 restaurants in Bikaner, 405 Domino's branches, and 774 cities. The README has been updated to prioritize the values visible in the latest SQL execution screenshots, where the results differ.

## 🚀 How to Run
1. Download the dataset from Kaggle.
2. Open DB Browser for SQLite.
3. Create or open an SQLite database.
4. Import the Swiggy dataset.
5. Open the **Execute SQL** tab.
6. Run the data-cleaning queries.
7. Execute the analysis queries.
8. Review the results and compare them with the insights documented in this README.

## 📌 Conclusion
This project demonstrates how SQL can be used to transform a large restaurant dataset into meaningful business insights. By cleaning the data and applying aggregation, filtering, grouping, and sorting techniques, we can understand restaurant distribution, cuisine popularity, restaurant-chain presence, customer ratings, pricing patterns, and value-for-money locations across India.

The analysis provides a practical example of SQL-based Exploratory Data Analysis (EDA) and shows how data can support business decisions in the food-delivery industry.
