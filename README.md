# 🚆 UK Trains — End-to-End Power BI Analytics Capstone

**Digital Egypt Pioneers Initiative (DEPI) | Data Analytics Track — Junior Data Analyst**

An end-to-end interactive Power BI business intelligence solution analyzing **31,653 UK passenger rail journeys** and **£703,219 in net revenue** (January – April 2024). The project investigates why **£38,702 (5.50%)** in refund leakage occurs despite strong overall punctuality (**86.82%**) and delivers targeted operational and commercial recommendations.

---

## 🎯 Project Overview

UK Trains maintains high operational reliability across its network, yet loses **£38.70K** to ticket refunds over a four-month window. This project connects **train punctuality, delay durations, station bottlenecks, passenger demographics, and route pricing** into a unified Power BI report to answer three core business questions:

1. **Revenue & Demand Dynamics:** How do ticket tiers (Advance, Off-Peak, Anytime) and monthly seasonality impact net revenue?
2. **Reliability & Corridor Bottlenecks:** Which disruption causes, stations, and rail corridors drive disproportionate delays, cancellations, and refund payouts?
3. **Passenger Segmentation & Growth Levers:** Where are the biggest opportunities to smooth peak commuter congestion and increase Railcard adoption?

<img width="1318" height="736" alt="British Railways Project Info Graphic" src="https://github.com/user-attachments/assets/585477b0-8fd2-4576-9ca9-4db16350d915" />

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value | Context |
| :--- | :--- | :--- |
| **Total Journeys** | **31,653** | Distinct transactions across UK rail corridors (Jan – Apr 2024) |
| **Net Revenue** | **£703,219** | Completed journeys without refund requests (`Refund Request = "No"`) |
| **Total Refund Leakage** | **£38,702** | **5.50%** refund-to-revenue ratio (`Refund Request = "Yes"`) |
| **Average Ticket Price** | **£23.44** | Mean fare across all ticket classes and tiers |
| **On-Time Punctuality** | **86.82%** | **27,481** journeys arrived on schedule |
| **Delayed Journeys** | **7.24%** | **2,292** journeys experienced arrival delays |
| **Cancelled Journeys** | **5.94%** | **1,880** journeys were cancelled |

---

## 🖥️ Dashboard Architecture (4 Interactive Pages)

### 1. Sales Analysis
* Tracks **Total Journeys (31.653K)**, **Net Revenue (£703.219K)**, **Total Refunds (£38.702K)**, and **Average Ticket Price (£23.44)**.
* Features dynamic slicers for **Ticket Type**, **Route**, and **Month**, alongside custom **Report Page Tooltips** showing monthly revenue trends on hover.
* Breaks down **Impact of Delay Duration on Refund**, exposing refund-to-revenue ratios across delay brackets (`0 Min.` up to `> 60 Min.`).
  
<img width="1040" height="586" alt="1-Sales Analysis" src="https://github.com/user-attachments/assets/bc0231e2-c1f5-408b-9f7b-1b2d65bb4d6f" />


### 2. Performance Analysis
* Contrasts **On-Time (27.481K)**, **Delayed (2.292K)**, and **Cancelled (1.880K)** journeys with interactive status filters.
* Separates **Leading Disruption Causes** (Weather, Technical Issue, Signal Failure, Staff Shortage, Traffic) across delayed vs. cancelled outcomes.
* Ranks **Top 5 Departure Stations**, **Top 5 Arrival Destinations**, and **Top Stations in Delayed & Cancelled Journeys**.

<img width="1039" height="590" alt="2-Railway Analysis" src="https://github.com/user-attachments/assets/6366ea2b-6f30-44e8-be5a-d045110e1d62" />


### 3. Passengers Analysis
* Segments travelers into **Non-Railcard Holders (20.918K / 66.09%)** vs. **Railcard Holders (10.735K / 33.91%)** across **Adult (4,846)**, **Disabled (3,089)**, and **Senior (2,800)** cards.
* Analyzes **Ticket Class** (`90.34%` Standard vs. `9.66%` First Class) and **Ticket Type Distribution**.
* Maps **Peak Hours for Passenger Journeys** across days of the week via an hourly line chart and conditional-formatted heatmap matrix.

<img width="1040" height="587" alt="3-Passengers Analysis" src="https://github.com/user-attachments/assets/5a6c627d-54d9-4c98-b785-712242839bb2" />


### 4. Routes Analysis
* Highlights **Most Popular**, **Least Popular**, **Most Cancelled**, and **Most Delayed** routes.
* Provides a full **Route Performance Matrix** detailing Journeys, Revenue, Revenue per Trip, Refund, Refund %, On-Time Journeys/%, Delayed Journeys/%, and Cancelled Journeys/% for every corridor.

<img width="1040" height="589" alt="4-Routes Analysis" src="https://github.com/user-attachments/assets/3d93bf3b-70b8-4af2-8a80-1351c1a5e6c1" />

---

## 💡 Key Analytical Insights

* **Advance Tickets Lead Revenue:** Advance fares generated **£294K (41.75%)** of total revenue, outperforming Off-Peak (**£209K / 29.75%**) and Anytime (**£200K / 28.50%**).
* **February Dip & March Rebound:** Net revenue dropped **20%** in February (**£151.53K**) before rebounding **22%** in March (**£184.59K**), coinciding with March's peak disruption volume (**642** delays and **495** cancellations).
* **Delays Cost Twice as Much as Cancellations:** Delayed journeys drove **~£26K** in refunds compared to **~£13K** from cancellations. Short delays of **≤ 1 Min.** (**£12,215** refunded; **325.41%** refund-to-revenue ratio) and **1–5 Mins.** (**£5,239** refunded; **260.26%** ratio) triggered massive payouts on high-fare long-distance tickets.
* **Weather vs. Infrastructure Root Causes:** **Weather** was the primary driver of delays (**528** delays vs. **201** cancellations), whereas **Signal Failures** (**274** cancellations) and **Staff Shortages** (**210** cancellations) were the leading causes of outright cancellations.
* **Corridor Profitability Contrast:**
  * **London Kings Cross to York** is the flagship trunk corridor, generating **£179,498** across **3,922** journeys with **91.61%** punctuality and just a **2.06%** refund rate.
  * **Manchester Piccadilly to London Euston** suffered a **69.57%** delay rate (**240** of **345** trips), resulting in **£8,724** refunded out of **£25,136** earned (**34.71%** refund rate — **22.5%** of all network refunds).
  * **Liverpool Lime Street to London Euston** logged the highest delay count (**780** delayed trips), while **London King's Cross to Manchester Piccadilly** (**366**), **Manchester–Liverpool** (**290**), and **London Paddington–Reading** (**286**) led cancellations.
* **Twin Commuter Rush Peaks & Loyalty Gap:** Passenger demand surges during the morning rush (**6:00 AM – 8:00 AM**, peaking at **3,112** trips at 6:00 AM) and evening rush (**4:00 PM – 6:00 PM**, peaking at **2,520** trips at 4:00 PM). Meanwhile, **66.09%** of passengers travel without a Railcard.

---

## 🧹 Data Cleaning & ETL Pipeline (Power Query)

The raw `railway` dataset (**21 columns**, **31,653 rows**) was transformed in Power Query across **24 applied steps** to achieve **100% valid, 0% error, and 0% empty** column quality:

1. **Header & Locale Standardization:** Promoted headers and applied regional locale conversions (`Changed Type with Locale` 1–6) so UK dates (`DD-MMM-YY`), departure/arrival times, and GBP currency values parsed accurately.
2. **Duration & Delay Calculation:** Added custom duration columns, converted time deltas to total minutes (`Duration.TotalMinutes`), and applied `Number.Abs` (`Calculated Absolute Value`) to eliminate negative duration anomalies.
3. **Text & Delimiter Cleansing:** Standardized category labels (`Replaced Value` / `Replaced Value1`), extracted clean text prefixes (`Inserted Text Before Delimiter`), and filtered out invalid/incomplete records (`Filtered Rows` / `Filtered Rows1`).
4. **Schema Finalization:** Renamed columns for business readability and enforced strict numeric, date, time, and text data types (`Changed Type1`, `Changed Type2`).

---

## 📐 Data Modeling & DAX Measures

The semantic model connects the `railway` fact table to a dynamic **`Date Manager`** calendar dimension (`CALENDAR(DATE(2023, 1, 1), DATE(2024, 12, 31))`) and includes **44 DAX expressions**:

* **Core Revenue & Volume Measures:** `Total Journeys`, `Revenue`, `Total Refund`, `Refund %`, `Revenue per Trip`, `Avg. Ticket Price`, `Avg. Journey Time`, and ticket-tier splits (`Advance`, `Off-Peak`, `Anytime`).
* **Operational Punctuality Measures:** `On Time Journeys`, `On Time %`, `Delayed Journeys`, `Delayed %`, `Cancelled Journeys`, and `Cancelled %`.
* **Time Intelligence & Dynamic Formatting:** `Previous Month Revenue`, `Previous Month Journeys`, `MoM Revenue %`, `MoM Journeys %`, plus conditional KPI formatting measures (`Growth Revenue Label`, `Growth Revenue Color`, `Growth Journey Label`, `Growth Journey Color`) that invert color logic when delays or cancellations rise.
* **Passenger & Calculated Columns:** `Railcard Holders Percentage`, `Ticket Type Percentage`, `Delay Min. Group` (7 delay buckets), `Routes`, `Departure Hour`, `Time Period` (`AM`/`PM`), and `Railcard Holder Status`.

---

## 🚀 Strategic Business Recommendations

1. **Curb Corridor Refund Leakage (`Manchester–Euston` & `Liverpool–Euston`):**
   * Add **4–6 minute timetable buffers** on the Manchester–Euston corridor to reduce its **69.57%** delay rate and mitigate high-fare short-delay payouts.
   * Prioritize signal infrastructure maintenance around **Manchester Piccadilly** (**354** delays, **290** cancellations). Cutting Manchester–Euston refunds by half saves **~£4.4K per quarter**.
2. **Smooth Twin Peak & Seasonal Demand (`6–8 AM`, `4–6 PM`, & `February`):**
   * Launch dynamic **shoulder-hour Advance discounts** outside **6:00–8:00 AM** and **4:00–6:00 PM** to shift price-sensitive Standard Class commuters (`90.34%`) out of peak crowding.
   * Introduce winter weekend promotional campaigns to close the **20% February revenue dip** (**~£37K** gap vs. January).
3. **Expand Railcard Loyalty Conversion (`20,918` Non-Railcard Journeys):**
   * Integrate a one-click **Digital Railcard checkout prompt** targeting repeat Standard Class travelers within the **66.09%** non-cardholder segment to lock in recurring Advance ticket bookings.

---

## Project Documentation

-   **Project Presentation** -- [Great_British_Railways_Project_Presentation.pdf](https://github.com/user-attachments/files/36114719/Great_British_Railways_Project_Presentation.pdf)

  
-   **Business Insights Report** -- summarizes the main dashboard
    findings and analytical observations. [Great_British_Railways_Business_Insights_Report.pdf](https://github.com/user-attachments/files/36114380/Great_British_Railways_Business_Insights_Report.pdf)

-   **DAX Documentation** -- lists the measures, formulas, and
    explanations. [Great_British_Railways_DAX_Documentation.pdf](https://github.com/user-attachments/files/36114532/Great_British_Railways_DAX_Documentation.pdf)


-   **Data Cleaning Documentation** -- outlines the Power Query workflow
    and data-quality checks. [Great_British_Railways_Data_Cleaning_Documentation.pdf](https://github.com/user-attachments/files/36114562/Great_British_Railways_Data_Cleaning_Documentation.pdf)


---

## 🛠️ How to Use

1. Clone or download this repository.
2. Open `UK Trains.pbix` in **Microsoft Power BI Desktop**.
3. Use the **left navigation sidebar** to switch between **Sales**, **Performance**, **Passengers**, and **Routes** analysis pages.
4. Hover over charts to view dynamic **Monthly Revenue tooltips**, and use top slicers to filter by **Ticket Type**, **Route**, **Month**, or **Journey Status**.

---

*Developed as part of the **Digital Egypt Pioneers Initiative (DEPI)** — Data Analytics Capstone Project.*
