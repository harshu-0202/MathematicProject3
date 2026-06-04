# 📊 Spread Locator – Statistical Distribution Analysis

## 🔍 Project Overview

This project analyzes customer transaction behavior using probability distributions and statistical modeling techniques.  
The goal is to identify which statistical distributions best describe transaction occurrences, counts, and transaction amounts.

The project combines theoretical understanding with practical implementation using Python.

---

## 📁 Dataset

Dataset used in this project:

🔗 **CSV File:**  
[spread_locator_dataset.csv](./spread_locator_dataset.csv)

Columns included:

- `transaction_id` – Unique transaction identifier  
- `customer_id` – Unique customer identifier  
- `transaction_amount` – Transaction value (₹)  
- `transaction_date` – Date of transaction  
- `transaction_count` – Weekly transaction count  
- `region` – Customer region (North, South, East, West)  
- `transaction_status` – Success / Failure  

---

## 🛠 Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Statsmodels
- Matplotlib
- Seaborn
- Jupyter Notebook
 

---

## ⭐ Final Conclusion

Real-world transaction data does not perfectly follow Normal distribution.  
Log-Normal and Power Law models better capture financial transaction behavior, while Poisson and Binomial effectively model event frequency.

This project demonstrates strong understanding of statistical theory with practical implementation.
