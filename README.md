# House prices, with an honest range

Estimates what a house in Ames, Iowa sells for, and states how wrong the estimate could be.

![Actual against estimated price, with the 80% range](assets/result.png)

## Results

- Mean error of $10,742 on 483 locked-away sales. Price per square foot by neighbourhood gives $26,361
- 81% of estimates land within 10% of the sale price
- Ridge regression beat gradient boosting in 14 of 15 folds
- The 80% price range holds 81% overall, but only 68% for the cheapest fifth of houses

## What is inside

- Tests whether "missing" really means "none"
- Preprocessing inside a pipeline, so the test data stays unseen
- Conformal prediction ranges, checked per price band
- Trained on 2006-2008 and tested on 2009-2010

## Run it

```bash
git clone https://github.com/tusharkhanna575/Predicting-Housing-Market-Trends-with-AI.git
cd Predicting-Housing-Market-Trends-with-AI
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

Ames housing data, 2,930 sales, compiled by Dean De Cock (2011).

## Limits

One small city, 2006-2010. Covers normal sales only, not foreclosures or part-built houses.

---

Day 3 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
