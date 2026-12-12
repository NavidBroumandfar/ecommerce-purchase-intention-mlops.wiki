# E-commerce Purchase Intention MLOps

**Which model would you use if every unnecessary customer intervention cost money?**

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/ecommerce-purchase-intention-mlops/05416cbe57a20df429e9d15310c44365278ce6ef/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/ecommerce-purchase-intention-mlops/05416cbe57a20df429e9d15310c44365278ce6ef/docs/visuals/workflow.svg" alt="Session features feed two candidate models. The selected pipeline supports local predictions and evaluation.">
</picture>

The [held-out comparison](https://github.com/NavidBroumandfar/ecommerce-purchase-intention-mlops/blob/main/reports/model_results.md) contains 382 sessions that ended in a purchase. Read the confusion matrices at the recorded thresholds before choosing a model.

| Outcome | Logistic regression | Random forest |
| --- | ---: | ---: |
| Buyers identified | 284 | 181 |
| Buyers missed | 98 | 201 |
| Non-buyers flagged | 294 | 57 |

## Make the trade-off explicit

Switching to the random forest would flag 237 fewer non-buyers and miss 103 additional buyers on this test split. Its stronger ranking score, a ROC-AUC of 0.916, leaves a business question open. What is the cost of each kind of error?

As a first exercise, give each unnecessary contact a cost of one unit. If a missed buyer costs three units, the extra misses cost 309 units, more than the 237 saved. These are illustrative costs. A purchase prediction alone cannot establish that contacting someone changes the outcome.

The [project overview](https://github.com/NavidBroumandfar/ecommerce-purchase-intention-mlops/blob/main/README.md) explains how to train and evaluate the models. For an actual decision, choose a threshold using separate validation data and measure the effect of the intervention.
