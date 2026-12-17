# Hotel booking cancellations

Data Mining individual project. Two hotels in Portugal (a city hotel in Lisbon and a resort in the Algarve) lose about 37% of their bookings to cancellations.
This project looks at who cancels, builds a model that flags risky bookings when they're made, groups the guests who actually stay into segments,
and finds booking patterns with association rules. The results are turned into recommendations for the hotels.

The full write-up is in the report (PDF, submitted on Canvas). All the code and outputs are in [hotel_bookings.ipynb](hotel_bookings.ipynb).

## Data

| Source | What it is | Direct URL |
|---|---|---|
| Hotel booking demand (Antonio, Almeida and Nunes, 2019) | 119,390 bookings with arrival dates from July 2015 to August 2017, 32 columns | https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv |
| ISO 3166 countries with regional codes | country code to region / sub-region, used to group the guests' countries | https://raw.githubusercontent.com/lukes/ISO-3166-Countries-with-Regional-Codes/master/all/all.csv |

The original paper describing the hotel data: Antonio, N., de Almeida, A. and Nunes, L. (2019) "Hotel booking demand datasets", *Data in Brief*, 22, pp. 41-49. https://doi.org/10.1016/j.dib.2018.11.126

The notebook downloads both files into `data/` the first time it runs, so nothing has to be downloaded by hand. `data/` is in `.gitignore`.

## How to run

Python 3.12 was used.

```
python -m venv .venv
.venv\Scripts\activate          (on Mac/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook hotel_bookings.ipynb
```

Or run the whole thing from the command line (a few minutes):

```
jupyter nbconvert --to notebook --execute --inplace hotel_bookings.ipynb
```

Random seeds are fixed (`SEED = 42`), so the numbers should come out the same.

## What's in the notebook

1. Collecting the data (two sources)
2. Cleaning: missing values, impossible rows, country codes, joining the ISO regions
3. EDA: charts, a correlation matrix, chi-square tests with Cramér's V, Mann-Whitney U for lead time
4. Cancellation prediction: logistic regression, decision tree, random forest and gradient boosting against a baseline, 5-fold cross-validation, a grid search for the random forest, a 2017 test set, a leakage check on the country column, feature importances and choosing a threshold for the business
5. Guest segments with k-means (elbow and silhouette to choose k)
6. Association rules with Apriori (mlxtend)
7. Findings, recommendations and limitations

Charts are saved to `figures/`.

## Main results

- The final model (tuned random forest without the country column) gets ROC AUC 0.826 and PR AUC 0.785 on 2017 bookings it never saw. A random train/test split would have reported 0.871 because of 32k duplicate rows.
- Deposit type, previous cancellations, lead time and special requests drive the predictions.
- At a threshold of 0.6, 96% of the flagged bookings really were cancelled. Those cancellations were worth 1.5 million EUR of room revenue between January and August 2017.
- Four guest segments: last-minute short stays, planned holidays (49% of room revenue), families and premium stays (35% of revenue from 20% of stays) and weekend breaks.
- Among bookings without a deposit, online travel agent bookings with no special requests made 3-6 months ahead are cancelled 64.7% of the time.

## Limitations

The data stops in 2017 and covers two hotels. The country column looks unreliable for cancelled bookings, so it was left out of the final model. Booking IDs were removed from the data, so duplicate rows can't be checked.
