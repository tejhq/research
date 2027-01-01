# TejHQ research: market myths, tested on NSE data

Open, reproducible studies of popular beliefs about Indian markets. Each episode is a notebook that runs top to bottom in Google Colab on free data, measures one belief honestly, and shows every variant we tried.

> Data study, not investment advice. TejHQ is not registered with SEBI and does not recommend any security. Past patterns don't predict future returns. Built from files NSE publishes; not affiliated with NSE. NIFTY is a trademark of NSE Indices Ltd; TejHQ is not affiliated.

## Episodes

| # | Episode | Finding | Notebook |
|---|---|---|---|
| 1 | [Your backtest is lying](ep01-survivorship/) | Backtesting on today's index members overstated equal-weight returns by about 8 to 11 points a year versus point-in-time membership (NIFTY 50 +8.1, NIFTY 100 +8.7, NIFTY 500 +10.9; Jan 2011 to 30 Oct 2026, monthly, before costs). Dropping dead stocks adds up to about 2 more. These are sizes of a backtest error, not returns. [Write-up with charts](https://tejhq.dev/blog/survivorship-bias-nifty-backtests?utm_source=github&utm_campaign=research). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tejhq/research/blob/main/ep01-survivorship/survivorship_bias.ipynb) |

![Episode 1](ep01-survivorship/charts/hero_1600x900.png)

## Other studies

| Study | Finding | Notebook |
|---|---|---|
| [BANKNIFTY weekly straddles](banknifty-weekly-straddles/) | Four trading days before expiry, the at-the-money straddle cost 2.04% of strike on average and the index moved 1.96% (440 weekly expiries, Jun 2016 to Nov 2024, before costs). That gap is too small to tell apart from zero. Runs without a key. [Write-up with charts](https://tejhq.dev/blog/banknifty-weekly-straddle-backtest?utm_source=github&utm_campaign=research). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tejhq/research/blob/main/banknifty-weekly-straddles/banknifty_weekly_straddles.ipynb) |
| [NIFTY 100 dividend matching](dividend-matching/) | 602 of 2,134 NIFTY 100 dividends (28%) fail a join to daily prices on symbol and ISIN, because NSE's record carries an old ISIN or a later symbol (Jan 2012 to Nov 2026). Includes a fix. Runs without a key. [Write-up with charts](https://tejhq.dev/blog/nse-dividends-wrong-isin?utm_source=github&utm_campaign=research). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tejhq/research/blob/main/dividend-matching/dividend_matching.ipynb) |

![BANKNIFTY weekly straddles](banknifty-weekly-straddles/charts/hero_1600x900.png)

![NIFTY 100 dividend matching](dividend-matching/charts/hero_1600x900.png)

## How to run

1. Click the **Open in Colab** badge for an episode (or download the `.ipynb` and open it in Jupyter, Python 3.10+).
2. Run all cells. The first cell installs `polars`, `huggingface_hub`, `matplotlib` and the `tejhq` SDK if missing. The free sections download the public Hugging Face dataset [`tejhq/indian-markets`](https://huggingface.co/datasets/tejhq/indian-markets) (about 230 MB) and need no key. Episode 1 is pinned to [commit `4eed11b`](https://huggingface.co/datasets/tejhq/indian-markets/tree/4eed11b362d8f1927258c9aa9a92e6e6c1f4e2cf).
3. Optional: cells marked **Retail key** use TejHQ datasets that are not on Hugging Face (for episode 1, point-in-time NIFTY membership). Add your key as a Colab secret named `TEJ_API_KEY`, or set the environment variable. Without a key those cells print a note and stop; everything else still runs.
   - Free key: https://tejhq.dev/keys?utm_source=github&utm_campaign=research
   - Retail: https://tejhq.dev/upgrade?tier=retail&utm_source=github&utm_campaign=research

Every number is cut at a fixed date printed in the notebook, and each notebook that uses the Hugging Face dataset pins it to one commit, so results do not drift as the dataset updates. Found a flaw in a method? Open an issue; we will rerun and post the result either way.

## Important information

This material is for education and research into market data methods. It is not investment advice, a research report, a recommendation, or an offer to buy or sell any security. TejHQ is not registered with the Securities and Exchange Board of India (SEBI) as an investment adviser, research analyst or in any other capacity, and does not provide personalised advice or tell anyone what to buy, sell or hold.

The results describe what happened in historical data over the stated period. They are averages across many securities and do not describe any one security's future. Historical patterns can disappear, and backtested or hypothetical results have known limitations: they are prepared with hindsight, may not reflect transaction costs, taxes, slippage, liquidity or execution, and no real money was traded. Any names of companies or indices are used only to illustrate past data and are not a view on those securities.

The data was built by TejHQ from files published by National Stock Exchange of India Limited (NSE) and processed by TejHQ, including corporate action adjustments that may contain errors. TejHQ is not affiliated with, licensed by, or endorsed by NSE or NSE Indices Limited. NIFTY and related index names are trademarks of NSE Indices Limited. Data and code are provided "as is" without warranty of accuracy, completeness or fitness for any purpose.

Trading and investing in securities, and especially in futures and options, involve risk of loss. Consult a SEBI-registered investment adviser before making investment decisions. TejHQ, its founders and staff may hold positions in securities mentioned in historical examples; no example was chosen to influence any security's price.

## Licence

Code: MIT, see [LICENSE](LICENSE). Data is not covered by the MIT licence. Apart from small result tables kept beside some notebooks, it is not included here: it is downloaded at run time from TejHQ (the Hugging Face dataset under the terms on its dataset card, and the TejHQ API under the TejHQ terms). Charts and text: (c) TejHQ, shareable with attribution.
