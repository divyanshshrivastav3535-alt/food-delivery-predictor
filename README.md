# Food delivery time and late-order prediction

How long will an order take, and should dispatch expect a delay? This project uses simulated food orders from six Indian cities to answer both questions. A regression tree predicts delivery time in minutes. Logistic regression flags orders likely to arrive after the promised time.

[View the notebook with saved outputs](delivery_predictor_project.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/divyanshshrivastav3535-alt/food-delivery-predictor/blob/main/delivery_predictor_project.ipynb) · [View the dataset](data/food_orders_project.csv)

## Results

Of 3,440 original rows, 40 were duplicates and 15 had invalid delivery times. Both models use the same 2,369 training orders and 1,016 test orders, with a random seed of 42.

| Time model | Mean absolute error | Test R² |
| --- | ---: | ---: |
| Training average | 12.44 min | 0.000 |
| Linear regression | 6.33 min | 0.742 |
| Decision tree, depth 7 | **5.54 min** | **0.798** |

| Late-order model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 88.9% | 84.8% | 77.3% | **0.809** |
| Decision tree, depth 5 | 87.1% | 85.9% | 68.9% | 0.765 |

Predicting every order would be on time gives 69.6% accuracy and catches zero delays. Logistic regression caught 239 of 309 delays, missed 70 and raised 43 false alarms.

## Example predictions

| Order | Promise | Estimated time | Typical range | Late warning |
| --- | ---: | ---: | ---: | --- |
| Chennai · Low traffic | 30 min | 27 min | 22–31 min | No |
| Kolkata · High traffic | 55 min | 82 min | 73–91 min | Yes |
| Jaipur · Traffic jam | 40 min | 144 min | 135–153 min | Yes |

The range uses the average absolute error for a delivery-time band. It has no guaranteed coverage. The notebook shows how orders exactly at 30 or 50 minutes affect the band summaries.

## Run the notebook

**Google Colab** — Open the Colab link above, download the CSV from this repository and upload it to the session's Files panel. Choose **Runtime → Run all**. The notebook detects the uploaded CSV before trying Google Drive.

**Local Jupyter** — Clone or download this repository and run the following commands inside the project directory using Python 3.12.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook delivery_predictor_project.ipynb
```

Keep the CSV in the `data/` folder. Run the cells in order. To test another order, edit one of the three calls to `estimate_delivery()` in Task 4.

## Scope

This educational project uses the supplied simulated course dataset. Traffic level, distance and promised time ranked highest in the regression tree. Their importance describes how the model predicts, without establishing causation. A live checkout system would need estimates of kitchen preparation time and rider workload available at order placement, then validation on new orders.
