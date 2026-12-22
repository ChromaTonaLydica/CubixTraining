
# Chicago Taxi Trips

The project demonstrates a complete data engineering workflow, from scheduled daily collection of raw data through building analytical datasets and visualizing the results.

---

## 📌 Project Overview

This project combines publicly available datasets to analyze **Chicago taxi trips** together with **historical weather data**.

### Data Sources

- Chicago Taxi Trips Dataset
- Open-Meteo Historical Weather API

---

## 🛠️ Technologies

- Python
- Pandas
- SQL
- AWS Lambda
- Amazon S3
- Amazon Glue
- Amazon Athena
- Git & GitHub
- Jupyter Notebook
- Matplotlib

---

## 📊 Project Workflow

1. Collect taxi trip data from the Chicago Data Portal.
2. Collect historical weather data from the Open-Meteo API.
3. Store the raw datasets as .csv files in Amazon S3.
4. Transform and clean the data using Python and Pandas in AWS Lambda.
5. Build analytical datasets from .csv files by Amazon Glue crawlers.
6. Analyze the data using SQL in Amazon Athena.
7. Create datamodel locally in VS Code for visualizations with Matplotlib.

---

## 📂 Repository Structure

```text
images/
src/
├── homeworks/
└── notebooks/

```

---

## 📈 Example Visualizations

### Top 10 Taxi Companies by Fare Revenue

<img src="images/top_10_companies.png" width="700">


### Number of Taxi Trips by Weekday

<img src="images/taxi_trips_by_weekday.png" width="700">


### Distribution of Trip Distances

<img src="images/distribution_of_trip_distances.png" width="700">


### Payment Type Distribution

<img src="images/payment_type_distribution.png" width="700">


### Average Number of Taxi Trips by Rain Intensity

<img src="images/average_taxi_trips_by_rain_intensity.png" width="700">
---

## 🎯 Learning Objectives

This project provided hands-on experience with:

- Python programming
- Data transformation using Pandas
- REST API integration
- AWS cloud services
- SQL data analysis
- Git version control
- Data visualization

---

## 👤 Author

**Peter Somi**

Completed as part of the **Cubix Data Engineering Training**.