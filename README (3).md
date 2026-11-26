# Olist E-commerce: Marketplace Analytics and Delivery Prediction

DSC8307 Data Mining, Modelling and Analytics — Final Examination Project (Advent 2026), Uganda Christian University.

One Jupyter notebook, `B35095.ipynb`, answers all five exam tasks using the KDD process:

1. **Data exploration and preparation** – key checks, missing values, date checks, location cleaning, one order-level table.
2. **Categories bought together** – association rules (support, confidence, lift) with Apriori, significance tests and stability checks.
3. **Seller segmentation** – Hopkins test, k-means (elbow and silhouette), compared with k-medoids, Ward and a Gaussian mixture.
4. **Unusual orders** – business rules plus four detection methods (Mahalanobis, nearest-neighbour, LOF, Isolation Forest), giving a ranked list of orders to review.
5. **Delivery prediction** – late delivery (logistic regression, decision tree, random forest, gradient boosting) and delivery days (linear regression, ridge, random forest, gradient boosting), tested on later data.

## Requirements

- Python 3.13 (tested with 3.13.5)
- The packages in `requirements.txt`

## How to run

1. Download the nine CSV files of the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.
2. Put the nine CSV files in the same folder as `B35095.ipynb`.
3. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook. In the **"Loading datasets"** cell (the second code cell), change the path in this line to the folder on your own computer:
   ```python
   os.chdir(r"C:/Users/Irenenm/Desktop/masters2025/YR 2 SEM 11/Data Mining/Final Exam")
   ```
5. Run all cells from the top (**Kernel → Restart & Run All**). A full run takes about 7–8 minutes.

The figures are saved to `figures/` and the result tables to `outputs/`. The notebook is also committed **with its outputs**, so all results can be read without running it.

## Repository contents

```
B35095.ipynb       the complete analysis (run top to bottom)
requirements.txt   package versions used
README.md          this file
figures/           figures used in the report
outputs/           result tables (association rules, seller segments, orders for review, model results)
```

## Known issues

- **Data is not included.** The CSV files are large, so they are not stored in this repository; download them from the Kaggle link above.
- **Windows 11 warning.** scikit-learn may print a warning about `wmic` when counting CPU cores. The notebook sets `LOKY_MAX_CPU_COUNT` to avoid it; the warning is harmless.
- **Library versions.** Other scikit-learn versions can change the gradient-boosting results slightly (in the second or third decimal place). The conclusions do not change.

## Use of AI

An AI assistant (Claude, Anthropic) was used to help design the analysis, write the code and draft the report. Details are given in the "Statement on the Use of AI" section of the report.

## Data licence

Olist and A. Sionek, *Brazilian E-Commerce Public Dataset by Olist*, Kaggle, 2018. Licensed under CC BY-NC-SA 4.0.
