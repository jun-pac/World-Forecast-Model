# World Forecast Model

Forecasts of the real future, written before the outcome is known, with a proof of the time each one was written.

Site: https://jun-pac.github.io/World-Forecast-Model/

## What is in this repository

| Folder | Content | Rule |
|---|---|---|
| `predictions/` | One JSON file per market and decision time: the market's bid and ask at the decision time and the model's forecast for every contract. Next to it a `.ots` file. For a target without a market (Seoul housing) the file holds a fixed reference forecast in place of bid and ask. | A file is never changed after it is added. |
| `outcomes/` | One JSON file per prediction file, added after the outcome is known. Where the outcomes of one prediction file become known at different times (Seoul housing: after 1 week, 4 weeks, 12 weeks, and when the month's transactions are published), one file per part: `<prediction file>__<part>.json`. | Added only; never changed. |
| `data/index.json` | The two folders merged, with scores. Rebuilt by a script; the page reads it. | Derived; can be rebuilt from the two folders. |
| `index.html` | The page. | |

Once a market is on this site, every forecast of that market is published, every week, whatever the forecast looks like.
Nothing is left out and nothing is removed.

## The proof of time

Each prediction file is stamped with [OpenTimestamps](https://opentimestamps.org): the SHA-256 of the file is committed
to the Bitcoin block chain, which shows that the file existed, with exactly these bytes, before that block. To check one:

    pip install opentimestamps-client
    ots verify predictions/<file>.json.ots

The commit time in this repository is a second, weaker record of the same thing. Each prediction file also holds the
SHA-256 of the previous prediction file of the same market, so the files of a market form a chain.

## Measures

- Squared error = (x − outcome)², averaged over contracts; lower is better. x is the model's forecast or the market's mid
  price (the average of best bid and best ask) at the decision time. The outcome is 1 or 0 for a contract that has
  settled, or the mid price at the target time when the target is a later price.
- Profit = what one contract per forecast would have earned at the real bid and ask, in cents; higher is better. If the
  forecast is above the ask, buy at the ask; if it is below the bid, sell at the bid; otherwise no trade. The position is
  closed at the outcome (settled contract) or at the opposite side of the book at the target time. Fees are not included.

## Seoul housing (no market price)

Every Thursday 15:00 UTC, for Seoul and each of its 25 districts: the change in percent of the Korea Real Estate Board's
weekly apartment sale index and jeonse (deposit lease) index over the next 1, 4 and 12 weeks, counted from the survey
published that day, and the Board's official number of apartment sale transactions of the month. 182 numbers a week.

- Error = (x − outcome)², in percentage points squared; for transactions (log10(x + 1) − log10(outcome + 1))². Lower is better.
  x is the model's forecast or the reference.
- Reference = the change of the same index and area over the same number of weeks ending at the survey published on the
  decision day; for transactions, the newest month published at the decision time. It is a simple rule fixed before the
  first run, not a market price.
