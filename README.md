
# Marketing Analytics Project – Week 6

## 1. Project Overview

This project focuses on analyzing digital marketing campaign performance using Python.

The objective is to automate the calculation of key marketing performance indicators (KPIs) and compare the effectiveness of different advertising campaigns.

The dataset contains performance data from three hypothetical Meta Ads campaigns for a Moroccan digital agency.

## 2. Business Objective

The marketing team wants to identify which campaign generates the best results based on advertising costs, customer acquisition, and revenue.

The analysis aims to answer the following questions:

- Which campaign generates the highest CTR?
- Which campaign has the lowest CPC and CPL?
- Which campaign converts the most leads into orders?
- Which campaign generates the highest ROAS?

## 3. Dataset

File: `data.csv`
Colonne	Signification
campaign	Nom de la campagne
date	Date de diffusion
spend_mad	Dépenses publicitaires en MAD
impressions	Nombre d'affichages
clicks	Nombre de clics
leads	Nombre de prospects
orders	Nombre de commandes
revenue_mad	Chiffre d'affaires généré
placement	Emplacement publicitaire


## 4. Tools and Technologies

- Python
- Jupyter Notebook
- CSV
- Python Lib (pandas)

## 5. Analysis Process

The project follows these steps:

1. Import the CSV dataset.
2. Explore and read the data using Python.
3. Cleaning data.
4. Aggregate campaign performance pandas.
5. Calculate marketing KPIs.
6. Identify the best-performing campaign.


## 6. Marketing KPIs

The following indicators were calculated:

- **CTR:** Click-through rate.
- **CPC:** Cost per click.
- **CPM:** Cost per thousand impressions.
- **CPL:** Cost per lead.
- **Conversion Rate:** Percentage of leads converted into orders.
- **ROAS:** Return on advertising spend.

## 7. Key Findings

- Le meilleur CTR est de 3.00 chez la campagne "Darija Courses"
- Le CPL le plus faible est de 2.42 chez la campagne "Darija Couses"
- Le meilleur taux de conversion est de 36.67 chez la campagne Darija Courses
- Le meilleur ROAS est de 45.52 chez la campagne Darija Courses

## 8. Marketing Recommendations

- Les campagnes "Argan Care" et "Riad Booking" ont un ROAS faible, ainsi que le taux de conversion et le CTR, cela peut etre explique par: une publication ou un offre qui n'attire pas beaucoup de personne ou attire une mauvaise qualite de prospects, un problème après le clic : offre, page de réservation ou processus de réservation..

## 9. Project Structure

```text
projet6/
│
├── data.csv
├── projetweek6.ipynb
└── README.md
```

## 10. Conclusion

This project demonstrates how Python can be used for marketing campaign analysis.

It also provides practical experience with CSV files, pandas and marketing KPI calculations.

