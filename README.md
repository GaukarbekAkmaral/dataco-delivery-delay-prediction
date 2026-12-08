# Predicting Late Deliveries at Order Time

Data Mining final project by Akmaral Gaukarbek and Kamilla.

## Project goal

We use information available when an order is placed to predict whether it will be marked as late (binary classification, `Late_delivery_risk`). Each order receives one prediction. We use earlier orders for training and reserve later orders for the final evaluation.

Research questions:

1. How does the percentage of late orders vary by shipping mode, order region and scheduled shipping time?
2. Which of the four models achieves the highest F1-score for late orders during cross-validation, and how does it compare with the baseline?
3. What percentage of late orders does Gradient Boosting identify when reviewing the top 10%, 20%, 30%, or 50% of orders, and how does this compare with random selection?

## Dataset

[DataCo Smart Supply Chain on Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

180,519 order-item rows and 53 columns. The notebook combines them into 65,752 orders (one row per order).

## How to run

1. Download `DataCoSupplyChainDataset.csv` from the dataset page.
2. Place the CSV in the same folder as `delivery_delay_prediction.ipynb`.
3. Install the libraries: `pip install -r requirements.txt`
4. Open the notebook in Jupyter and run the cells from top to bottom (Restart & Run All). The sections depend on each other, so they must run in order. A full run takes roughly 10 to 30 minutes, mostly for the Random Forest and Gradient Boosting grid searches. All random seeds are fixed (`random_state=42`).

## Files

```
.
├── README.md
├── requirements.txt
├── delivery_delay_prediction.ipynb     # all code and the written analysis
├── DataCoSupplyChainDataset.csv        # downloaded by you (see above)
├── report/                             # project report
└── presentation/                       # slides
```

## Notebook structure

| Sections | Content |
|---|---|
| 1-4 | Problem, objectives, research questions, dataset and target |
| 5-6 | Loading, initial checks, order-level dataset, chronological train-test split |
| 7 | Exploratory data analysis |
| 8 | Data preprocessing |
| 9 | Feature engineering and selection |
| 10 | Evaluation strategy and baseline |
| 11-13 | Logistic Regression, Decision Tree, Random Forest, Gradient Boosting |
| 14 | Model comparison, final test evaluation, top 10% highest-risk orders |
| 15 | Feature importance and error analysis |
| 16 | Conclusions, limitations and future improvements |

## Team contributions

| Team member | Notebook sections |
|---|---|
| Akmaral Gaukarbek | 1-7 Problem definition, objectives, research questions, dataset, loading, order-level dataset and train-test split, EDA<br>10-12 Evaluation strategy, baseline, Logistic Regression, Decision Tree<br>14 Model comparison, final test evaluation, top 10% highest-risk orders<br>16 Conclusions, limitations and future improvements |
| Kamilla Erlan| 8-9 Data preprocessing, feature engineering and feature selection<br>13 Random Forest and Gradient Boosting<br>15 Feature importance and error analysis |
