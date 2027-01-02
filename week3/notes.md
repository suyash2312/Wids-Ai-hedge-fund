# Week 3 – Technical and Sentiment Analysts

## 1. Results

I tested both analysts on BSE, HDFC Bank and ITC.

| Stock     | Technical Signal | Sentiment Signal |
| --------- | ---------------- | ---------------- |
| BSE       | Neutral          | Bullish          |
| HDFC Bank | Neutral          | Neutral          |
| ITC       | Neutral          | Bullish          |

Both analysts gave a neutral signal for HDFC Bank. For BSE and ITC, the technical signal was neutral while the sentiment signal was bullish.

For a one month view, I would give slightly more importance to technical analysis because it is based on recent price and volume data. News sentiment is also useful, but some headlines may not be directly related to stock performance.

## 2. Checker Results

The checker flagged one ITC headline about a metallic screw allegedly found in a Bingo! packet because it was not present in the original tool output. This could be an example of the analyst generating an incorrect headline.

## 3. Failure Case Testing

I tested an invalid ticker, Orient Paper and Titan.

- **Invalid ticker:** Both technical tools returned errors due to missing price data, but the analyst crashed instead of giving a proper response.
- **Orient Paper:** Only one relevant news headline was found, so the sentiment signal was neutral. The technical signal was bearish.
- **Titan:** The system identified Titan Company Limited correctly, but some headlines, such as a jewellery brand ranking, were not very useful for analysing stock sentiment.

## 4. Look-Ahead Bias

An LLM may already know what happened to a stock after a particular news headline because of its training data. This can make historical backtesting results look better than they actually are. For example, a model trained on data up to 2025 may know the outcome of events from 2023.

To reduce this problem in Week 5, we should use only information that was available at the time of prediction. We can also replace company names in headlines with names like "Company X" so that the model does not use its existing knowledge about the company.
