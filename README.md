# How India Spends on UPI: 2 Years of Daily Payment Trends (2024–2026)

A Python data analysis project looking at **761 days** of India's Unified Payments Interface (UPI) data from **August 2024 to August 2026**. The goal is to understand everyday Indian spending habits, that is, how small payments are replacing cash, how salaries shape monthly spending and how accurately we can predict daily UPI traffic.

---

## Key Takeaways

| Pattern | What the Data Shows | Why It Matters |
| :--- | :--- | :--- |
| **1. Everyday Small Payments Are Taking Over** | Daily payments grew **+63.8%** (482.7M → 790.6M), while average payment size dropped **-11.6%** (₹1,375 → ₹1,215). | People aren't just sending large transfers—they are using UPI instead of cash for chai, autos, and groceries. |
| **2. The Payday Spike** | Spending in the first week (Days 1–7) is **20.1% higher** than at month-end (₹95,420 Cr vs. ₹79,472 Cr/day). | Rent, EMIs, bills and fresh paychecks drive a clear surge at the start of every month, peaking at ₹1,31,735 Cr on March 2, 2026. |
| **3. Weekday Bills vs. Weekend Shopping** | Daily payment counts stay flat on weekends (~642M/day) while average payment size drops by **₹188** (₹1,371 → ₹1,183). | Bigger business and bill transfers slow down on Saturdays and Sundays while small everyday shopping keeps going. |
| **4. Predicting Future Traffic** | A simple forecast trained on the first 22 months predicted July–August 2026 within **2.7% average error**. | Even a basic weekly + payday model tracks national payment demand closely. |

---

## 1. About the Data

* **Dataset:** `upi_daily_master.csv` (761 consecutive days from Aug 1, 2024 to Aug 31, 2026 with no missing days).
* **Columns Used:** Daily transaction count (in Millions) and daily transaction value (in ₹ Crores).
* **New Metric Created:** **Average Payment Size (in ₹)** = `(Daily Value in Crores ÷ Daily Volume in Millions) × 10`.

---

## 2. Visual Findings

### Everyday Small Payments Replacing Cash
![2-Year UPI Growth and Average Payment Size](images/upi_2yr_trends.png)

Between August 2024 and August 2026, daily UPI payments jumped from **482.7 million to 790.6 million (+63.8%)**, while the total value grew at a slower pace (**+44.7%**). Because the number of transactions grew faster than the money spent, the average payment fell from **₹1,375 to ₹1,215**. This is clear evidence that UPI is replacing pocket cash for low-value daily purchases.

### The Payday Cycle & Weekend Effect
![Payday Spending Pattern and Weekday vs Weekend Payment Size](images/upi_payday_and_weekend.png)

* **Start of the month:** Daily spending spikes sharply between the 1st and 7th (averaging **₹95,420 Cr/day**) as salaries land and households pay rent, utilities and EMIs, before tapering down to **₹79,472 Cr/day** during the final week (Days 23–31).
* **Weekends:** People make just as many UPI payments on weekends (**642.7M/day**) as on weekdays (**641.2M/day**). But, each payment is **₹188 smaller** on average as office/business transfers pause while low-value transactions increase.

---

## 3. Forecast (July – August 2026)
![UPI Daily Payment Forecast](images/upi_forecast.png)

To test how predictable UPI traffic is, a standard time-series model (SARIMAX) was trained on the first **22 months** of data using only two signals: the **7-day weekly rhythm** and a **payday flag** for the first 5 days of each month. Tested on the **final 61 days (July–August 2026)**, it predicted daily UPI payments with an average error of **2.7%**. That is, in the July–August 2026 test period, on a typical day with 776 million UPI payments, the model's prediction was off by only about 21 million payments.

---

## Project Files

```text
upi-spending-trends/
├── data/
│   └── upi_daily_master.csv
├── images/
│   ├── upi_2yr_trends.png
│   ├── upi_payday_and_weekend.png
│   └── upi_forecast.png
├── notebooks/
│   └── UPI_Economics_Project.ipynb
└── README.md
```

---

## Tools Used and Data Sources

- Python
- Google Colab
- pandas
- Matplotlib
- Seaborn
- statsmodels

**Sources**: Daily UPI transaction volume and money transfer data was sourced from the [NPCI](https://www.npci.org.in/product/upi/product-statistics) website.
