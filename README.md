# Rail Refund Prediction: EDA and Logistic Regression

Exploratory data analysis and logistic regression on 30,686 UK rail journeys (synthetic MavenRail dataset, January to April 2024). The goal: understand ticket pricing and predict which delayed or cancelled passengers will ask for a refund.

Full write-up with tables, figures and code: [report.pdf](report.pdf)

## Questions

1. How do Standard and First Class ticket prices compare?
2. Does a medium-priced ticket (£10 to £30) change the odds of a refund request?
3. Which factors best predict a refund request?

## Key findings

- **Prices:** First Class median is £41, about four times the Standard median of £10. Both are right-skewed, so medians are reported rather than means.
- **Refunds only follow disruption:** none of the 26,565 on-time journeys had a refund request, so models were built on the 4,121 delayed or cancelled journeys.
- **Medium price effect:** a medium-priced ticket raises the odds of a refund request by about 1.42 times (p < 0.001), from 25.3% to 32.5%.
- **Best model:** payment method, delay reason, railcard, ticket type, journey status, price and delay length. Lowest AIC (3,230) and BIC (3,325), pseudo R² 0.33, accuracy 0.83, and the lowest log loss on a 20% holdout set (0.41).
- **Strongest drivers:** payment method (77% of debit card passengers asked for a refund, against 15% for credit card) and delay length (46% for delays up to 30 minutes, 0% over an hour).

![Ticket price by class](figures/price_by_class_boxplot.png)

## Method

| Step | What was done |
|---|---|
| Cleaning | Merged duplicate delay reasons ("Staff" and "Staffing"), kept "None" railcards as a real category, handled six missing times on the clock-change date |
| EDA | Summary statistics, boxplots, histograms and density plots of price by class |
| Modelling | Four nested logistic regression models compared on AIC, BIC, pseudo R², accuracy and holdout log loss |
| Interpretation | Odds ratios and predicted probabilities for example passengers |

## Tools

Python, pandas, statsmodels, seaborn, Matplotlib

## Limitations

- The data is synthetic, so the patterns show the method rather than real passenger behaviour.
- The medium-price model only splits tickets into two groups, so a £5 and a £50 ticket get the same probability.
- Eight example passengers are too few to judge the final model's predictions.
