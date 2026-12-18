# Predicting purchases from online shopping sessions

**Darya Klincheva** · MSc coursework in marketing analytics · R

**Elastic net classified 88.8% of sessions correctly but missed 227 of the 362 purchases.** I compared logistic regression with elastic net to see how well browsing behaviour identified sessions that ended in a sale. Because only 14.8% of test sessions led to a purchase, a model could achieve 85.2% accuracy simply by predicting no sales.

![Elastic net classified 2,167 sessions correctly. Of its 182 purchase predictions, 135 were correct. It identified 135 of 362 actual purchases.](purchase_outcomes.png)

## Did regularisation improve the predictions?

The models disagreed on **one of 2,441 test sessions**. Both identified the same 135 purchases. Elastic net reduced false alarms from 48 to 47. For a team trying to reach more potential buyers, that change made no difference to the number of purchases detected.

| Model | Accuracy | Precision | Recall | Specificity |
| --- | ---: | ---: | ---: | ---: |
| Always predict no purchase | 85.17% | Undefined | 0.00% | 100.00% |
| Logistic regression | 88.73% | 73.77% | 37.29% | 97.69% |
| Elastic net | 88.78% | 74.18% | 37.29% | 97.74% |

I used the original 80/20 split after removing 125 duplicate rows. I tuned 450 elastic net settings by ten-fold cross-validation on the 9,764 training sessions. Both fitted models used a 50% probability threshold on the held-out test set.

## Could a marketing team use this during a visit?

As an **additional check**, I refitted logistic regression without `PageValues`, a metric linked to completed transactions. It detected only 11 purchases, down from 135. This result shows how much the model relied on that field. It leaves open whether the information was available before checkout.

For a live application, I would first define when the team needs a prediction, rebuild the features using only information available by then, and choose a threshold using the relative costs of missed purchases and unnecessary offers.

## Run the analysis

Open [purchase_intent.Rmd](purchase_intent.Rmd) in RStudio with the [original CSV](online_shoppers_intention.csv) in the same folder. Install the packages once, then click **Knit** to generate the HTML report, chart and [model results](model_results.csv).

```r
install.packages(c("caret", "glmnet", "ggplot2", "rmarkdown", "knitr"))
```

The notebook reconstructs the original training and test sets directly from the CSV. It adds precision, F1 and the feature check to the original model comparison. The results table stores rates as fractions and includes the four confusion matrix counts.

## Data

Sakar, C. and Kastro, Y. (2018). [Online Shoppers Purchasing Intention Dataset](https://doi.org/10.24432/C5F88Q). UCI Machine Learning Repository. The CSV is redistributed unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). All transformations take place in the notebook.
