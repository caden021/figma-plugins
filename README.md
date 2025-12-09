# 🔬 Case Study: Analysis of Rating Metrics and Figma Plugin Characteristics for Classification of Popularity and Commerciality Levels

## 1. Introduction and Study Objective

This study utilizes a generated dataset comprising 213 records of various Figma plugins to analyze the relationship between user satisfaction (rating metrics) and fundamental plugin characteristics (commercial status and web presence).

The primary objective is to **determine which factors (Paid Status and Web Presence) significantly influence a plugin’s overall popularity (measured by the volume and distribution of 5-star ratings)**, and to establish a framework for classifying plugins based on their commercial profile and user perception.

## 2. Dataset Overview (data.csv)

The analysis is based on a structured dataset featuring 8 distinct variables for each of the 213 plugins:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `nama plugin` | String | Unique identifier for the plugin. |
| `rating 5` | Integer | Count of users giving a **5-star** rating (Highest Satisfaction). |
| `rating 4` | Integer | Count of users giving a 4-star rating. |
| `rating 3` | Integer | Count of users giving a 3-star rating. |
| `rating 2` | Integer | Count of users giving a 2-star rating. |
| `rating 1` | Integer | Count of users giving a **1-star** rating (Lowest Satisfaction). |
| `berbayar` | Boolean | **TRUE** if the plugin is paid/freemium, **FALSE** if completely free. |
| `memiliki web` | Boolean | **TRUE** if the plugin has dedicated external web documentation/site. |

## 3. Key Research Questions

The analysis seeks to answer the following questions:

* **Impact of Commercial Status:** Do paid plugins (`berbayar = TRUE`) exhibit a significantly higher or lower volume of 5-star ratings compared to free plugins?
* **Web Presence Correlation:** Does the existence of a dedicated external website (`memiliki web = TRUE`) correlate with a better distribution of ratings (i.e., fewer 1 and 2-star ratings) and overall higher satisfaction?
* **Popularity Measurement:** How can the raw rating counts be combined (e.g., using a weighted average or total installation count derived from ratings) to create a robust single metric for **Plugin Popularity Level**?
* **Classification:** How can we use the characteristics (`berbayar`, `memiliki web`) and the calculated Popularity Level to classify plugins into distinct categories, such as:
    * *High-Commercial, High-Satisfaction*
    * *Low-Commercial, High-Adoption*
    * *Niche/Utility Plugin*

## 4. Proposed Analytical Steps

1.  **Data Transformation:** Calculate the **Weighted Average Rating** (WAR) and the **Total User Base Approximation** (Sum of all ratings) for each plugin.
2.  **Exploratory Data Analysis (EDA):** Visualize the distribution of 5-star ratings across the two Boolean variables (`berbayar` and `memiliki web`) using box plots or bar charts.
3.  **Hypothesis Testing:** Perform T-tests or ANOVA to statistically confirm the relationship between the Boolean features and the WAR.
4.  **Classification Model:** Apply an appropriate machine learning algorithm (e.g., **Decision Tree** or **Logistic Regression**, similar to the model mentioned in the original title structure) to predict or classify the **Popularity Level** (e.g., Low, Medium, High) based on `berbayar`, `memiliki web`, and the other rating counts.

## 5. Expected Outcome

The expected outcome is a set of **actionable insights** for Figma plugin developers, clearly indicating whether investing in commercialization (making it paid) or investing in external support (creating a dedicated website/docs) offers a significant advantage in achieving high user satisfaction and widespread adoption.
