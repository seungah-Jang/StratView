# StratView main dataset (final)

Main analysis data of the thesis: news from January to June 2023, S&P 500 stocks.
Built from `../results_6months_typed.json` and `../final_events_6months.json` by keeping only
linked event–stock pairs (tag = Explicit or Implicit). Unrelated pairs are excluded. No values were changed.

| File | Contents |
|---|---|
| `results_6months_final.json` (.gz) | 55,092 event–stock pairs (20,865 Explicit, 34,227 Implicit). Each record has event_id, event_date, event_type, event_title, stock_code, stock_name, tag, and persona_responses: 8 strategy judgments (P1–P8), each with direction (action) and rationale. 440,736 judgments in total. |
| `events_6months_final.json` (.gz) | 4,637 events with title and description. Join with results on `event_id`. |
| `context_cards_final.json` (.gz) | 24,648 stock information cards: the financial data the model saw for each pair (price momentum, valuation, growth and profitability, financial health, market context). Join with results on `stock_code` and `event_date`; convert `.` to `-` in tickers before joining (BF.B and BRK.B appear as BF-B and BRK-B in the cards). Covers all 55,092 pairs. |
| `meta/counts.json` | Record counts used to check the filtering. |
| `meta/event_ids.json` | The 4,637 event IDs that appear in the linked pairs. |

Persona IDs: P1 Value, P2 Growth, P3 Momentum, P4 Macro, P5 Event-Driven, P6 Sector, P7 Credit, P8 Short-Bias.

The repository stores the JSON files gzip-compressed. To restore them, run `gunzip -k *.gz`.

## Data sources and terms of use

The stock information cards (`context_cards_final.json`) were computed from public sources:
SEC EDGAR (quarterly financial statements), FRED (FEDFUNDS, T10Y2Y, BAA10Y, UNRATE), and Yahoo Finance
through the yfinance library (prices, dividends, indices, Treasury yields, and some fundamentals).
The cards hold indicators computed at each event date, not raw price histories.

This dataset is shared for research and educational purposes only. It is not affiliated with or endorsed by
Yahoo, Moody's, or any other data provider. Users are responsible for complying with the terms of use of each source.
