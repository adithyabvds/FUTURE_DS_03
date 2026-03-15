# Customer Behaviour & Marketing Funnel Analysis

This project analyzes website traffic and user engagement data to understand how users interact with a website and move through a marketing funnel. The analysis focuses on identifying traffic sources, engagement patterns, and opportunities to improve marketing performance.

This work was completed as part of the **Future Interns Data Science & Analytics Internship – Task 3**.

---

## Project Objective

The objective of this project is to analyze website traffic data and understand user behaviour across different devices, browsers, and traffic channels. The analysis helps answer important business questions such as:

* Which sources drive the most traffic?
* Which devices show the highest engagement?
* How users interact with website pages
* How engagement metrics reflect user behaviour

---

## Dataset

The dataset used in this project is based on the **Google Analytics Customer Revenue Prediction dataset**. It contains website session information and visitor interaction metrics.

Key attributes used in the analysis include:

* Visitor ID
* Device category
* Browser
* Traffic source and medium
* Number of visits
* Pageviews
* Hits
* Session time

These variables help analyze user engagement and website interaction patterns.

---

## Tools & Technologies Used

* Python
* Jupyter Notebook
* Power BI
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Data Preparation

The dataset required preprocessing before performing analysis. The following steps were performed:

* Parsing nested JSON columns
* Flattening complex fields such as device, traffic source, and session metrics
* Handling missing values
* Converting columns into appropriate numeric or categorical types
* Creating additional engagement metrics

Derived features created during the analysis include:

* Engagement Score
* Bounce Flag
* Repeat Visit Indicator
* Pages per Hit
* Interaction Rate

These features helped provide deeper insights into user behaviour.

---

## Dashboard Overview

An interactive **Power BI dashboard** was developed to visualize traffic patterns and engagement metrics.

The dashboard consists of two main pages that summarize website performance and user interaction behaviour.

---

## Page 1 – Traffic Overview

This page provides a high‑level overview of website traffic and visitor distribution.

The dashboard highlights key performance indicators such as:

* Total Users
* Total Visits
* Total Pageviews
* Average Session Time

Visualizations on this page include:

* Visits by Traffic Source
* Visitors by Device
* Visits by Browser
* Device Distribution
* Visits by Medium

### Key Insights

* Desktop users generate the majority of website traffic.
* Organic search contributes the largest portion of visits.
* Chrome is the most commonly used browser among visitors.

---

## Page 2 – User Engagement Analysis

This page focuses on analyzing how users interact with the website after arriving.

Visualizations included:

* Engagement Score by Device
* Session Time Distribution
* Repeat vs New Visitors
* User Interaction by Device (Scatter Plot)
* Pageviews by Device

### Key Insights

* Desktop users demonstrate the highest engagement levels.
* Mobile users contribute moderate traffic but lower engagement compared to desktop.
* A large portion of visitors are returning users, indicating user retention.
* Higher pageviews and hits generally correspond to longer session durations.

---

## Marketing Funnel Interpretation

A simplified marketing funnel can be represented as:

Visitors → Engaged Users → Leads → Customers

Although the dataset does not directly contain purchase or lead data, engagement metrics such as pageviews, hits, and session time act as indicators of how users progress through the funnel.

Users with higher engagement are more likely to move further along the customer journey.

---

## Business Recommendations

Based on the analysis, the following recommendations are suggested:

* Improve the mobile user experience to increase engagement.
* Strengthen SEO strategies to leverage organic traffic.
* Optimize website responsiveness for tablet devices.
* Use remarketing campaigns to convert returning visitors into customers.

---

## Project Structure

```
FUTURE_DS_03
│
├── Analysis and Conclusion.html
├── Analysis and Conclusion.ipynb
├── Customer Behaviour Analysis Dashboard.pbix
├── Customer Behaviour Analysis Dashboard.pdf
├── Final Report.pdf
├── LICENSE
└── README.md
```

---

## Author

Adithya BV
B.Sc (Hons) Data Science & Analytics
M.S. Ramaiah University of Applied Sciences

GitHub: [https://github.com/adithyabvds](https://github.com/adithyabvds)
