
# Retail Sales Performance & Trend Analysis

## Project Overview
* **Objective:**
  * *Analyze the revenue trend*
  * *Find top revenue generators by categories & sub-categories*  
* **Dataset:** https://mavenanalytics.io/data-playground/global-electronics-retailer
  * *Dataset summary: The dataset contains customers, products, sales, stores data from January, 2016 - February, 2021.
    The data_dictionary.csv has the definitions of the data. We wont be using exchange_rates.csv because we will be calculating
    all in U.S.($) & since the 2021 data has only January & February data we will ignore it for the analysis.*
---  

## 📊 Dashboard Preview

<img width="1270" height="668" alt="dashboard gif" src="https://github.com/user-attachments/assets/f38b2d84-f620-454a-bcd5-4823a310b686" />



---


## 🛠️ Excel Tools & Techniques Used

* **Used Power Query to fetch the data & transformed the data for use**

<img width="1916" height="817" alt="Query" src="https://github.com/user-attachments/assets/a6a4cb53-400b-463f-9496-be8bb3f0c856" />

---

* **Used Power Pivot for data modelling**

<img width="1253" height="623" alt="Data Model" src="https://github.com/user-attachments/assets/3037eae8-4cec-4cfe-ac73-63577efd429d" />

---

* **Used Pivot Tables to summarize the data & DAX like 'SUMX', 'DIVIDE' for further Calculations**

## 📊 Key Insights & Findings

* **Seasonal Trends:**
 
   <img width="2843" height="919" alt="Revenue by year" src="https://github.com/user-attachments/assets/44b94e09-d890-480e-9974-8f144dd70b00" />
   <img width="1793" height="993" alt="unit sold" src="https://github.com/user-attachments/assets/aa9c6451-d405-47e2-a1f5-114e97f394fa" />

  

  * *Through 2016-2020 both the revenue & units sold  dips by 91% & 91.6% respectively in april.*

* **Impact on  gross margin due to seasonality**

  <img width="2277" height="930" alt="Gross Margin" src="https://github.com/user-attachments/assets/5cdce51f-d652-44e7-acec-db734b07ea68" />

  * *Even with the seasonality dip the gross margin is around 58%-60% in the month of April*

* **Top contributors of revenue generation by categories & sub-categories**

  <img width="1631" height="742" alt="category pareto chart" src="https://github.com/user-attachments/assets/c4fd0d9e-b118-41f2-8e3b-38edd6187520" />
  <img width="2365" height="993" alt="subcategory pareto chart" src="https://github.com/user-attachments/assets/c3854e1b-9e00-4c26-9afb-debe6db31e70" />
 
  * *Category wise Computers, Home Appliances, Cameras & Camcorders, Cell Phones , TV & Video contribute 80% of revenue generation*
  *  *Sub-Category wise Desktops, Televisions, Projectors & Screens, Water Heaters, Camcorders, Laptops, Movie DVD, Touch Screen Phones, Smart phones & PDAs,
     Refrigerators, Washers & Dryers, Digital  SLR Cameras, Monitors make the 80% contributor.*
* **Decrease in Gross  Profit & Revenue after 2019**

  
  <img width="2745" height="813" alt="gross profit 2" src="https://github.com/user-attachments/assets/d20e5d9c-1204-4246-89ee-06925fdd636c" />
  <img width="2843" height="919" alt="Revenue2" src="https://github.com/user-attachments/assets/ca39042f-1cc6-4708-af3b-8db6744a52cf" />
  <img width="2843" height="919" alt="Revenue by year" src="https://github.com/user-attachments/assets/42949556-531f-4c31-a314-b98daa2119c4" />

  * *After 2019 gross profit and revenue decreased by 49%*
  * *From 3rd chart we can see the January & February of 2020 had better start than previous years but from March it decline,
      it was also during this time the lockdown started. So, it is clearly evident Covid has majorly effected the business.*
    
## 💡 Business Recommendations  
* **Order less stocks leading to the seasonal dip month. Have a limited off season offers & discounted bundles to get the cash coming.**
* **For Covid expand the online market give attractive offers to attract customers.**
