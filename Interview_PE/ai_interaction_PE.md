# AI interaction transcript

## User

what is a credit limit

## Assistant

A **credit limit** is the maximum amount of credit a lender or financial institution is willing to extend to a borrower or counterparty.

- **Credit card:** If your limit is $5,000 and your balance is $2,000, you generally have $3,000 left to spend.
- **Counterparty risk:** If a firm sets a $10 million credit limit for a counterparty and measures its exposure at $7 million, it has used **70% of the limit** and has **$3 million of headroom**.

In the portfolio context, the **credit limit** is the cap the firm sets. **Exposure** is the amount measured against that cap. The firm can define exposure to include current amounts owed, potential future exposure, or both.

## User

For a portfolio/position, what does that mean?

## Assistant

For a portfolio or position, a **credit limit** is the maximum credit exposure your firm is willing to take on from a client or counterparty. The limit is usually set for the counterparty or a defined group of trades, and individual positions contribute to the exposure measured against it.

- **Position level:** If a derivative is worth $2 million to your firm, that $2 million may count as current exposure before collateral. You could lose that value if the counterparty defaults and you recover nothing.
- **Portfolio level:** If another trade with the same counterparty is worth −$500,000 to your firm, and both trades can be legally netted, the net current exposure is $1.5 million before collateral.

Suppose the counterparty has a **$5 million credit limit** and your firm measures **$3 million of exposure** after accounting for potential future exposure under its policy. The counterparty is using **60% of its limit**, with **$2 million of headroom**.

So if you see a $5 million credit limit next to a portfolio, it means the firm allows up to $5 million of **measured credit exposure**. The portfolio’s market value and trade notional are separate figures.

## User

If a portfolio have missing values, what are the common strategies to backfill the value>

## Assistant

In a portfolio, the right backfill depends on **which field is missing**. A missing price, a missing position quantity, and a missing credit limit each need different treatment.

| Missing field | Common way to fill it | What to watch for |
|---|---|---|
| **Position quantity** | Rebuild it from the last verified position using trades, settlements, and corporate actions. | Carrying forward yesterday’s quantity can miss a trade or a split. |
| **Market price** | Recover the same-day price from another approved source. If unavailable, use the last valid price within a defined staleness window or an approved valuation model. | A carried-forward price can understate moves in a volatile market. |
| **Market value or exposure** | Recalculate it from the underlying inputs. For a simple equity position, market value is quantity × price × FX rate, with FX applied if needed. | A calculated value inherits any gaps or estimates in its inputs. |
| **Historical scenario P&L** | Reprice the position using the scenario shocks. If the instrument lacks price history, an approved proxy such as a sector ETF can supply shocks. | Filling missing scenario P&L with zero can understate VaR and expected shortfall. |
| **Credit limit** | Retrieve the approved limit that was effective on the portfolio’s as-of date. | If no approved limit can be verified, flag utilization as unavailable. |

For example, if a portfolio is missing Friday’s price for a stock, first try to recover **Friday’s actual close**. If you use Thursday’s close as a fallback, record the price date and flag it as stale. Using Monday’s close for Friday’s risk calculation would introduce **look-ahead bias**.

A practical order is **recover the original value → reconstruct it from verified inputs → use a documented estimate → leave it missing and flag it**. Use zero only when you have evidence the value was actually zero, such as a verified closed position.

## User 

Why do I use `.copy()` and `.iterrows()` before scaling the scenario P&L?

## Assistant 

`.copy()` gives you a separate DataFrame to edit while preserving the original unit P&L. `.iterrows()` returns the index and contents of each position row. You use `_` for the unused index, then read the security ID and market value to scale the matching P&L column by `market_value_usd / 1_000_000`.

## User  

What do `.tolist()` and `.sum(axis=1)` do when I calculate `portfolio_pnl`?

## Assistant 

`.tolist()` turns the security IDs into a list you can use to select the matching columns. `.sum(axis=1)` adds those position results across each row, giving one portfolio result per scenario date. By default, pandas skips missing values in the sum, so a missing position result can silently produce a partial portfolio total.

## User  

What does `np.percentile(..., 97.2, method="linear")` return? How is that different from the `.mean()` I use next?

## Assistant 

The percentile gives you the 97.2nd-percentile loss cutoff, interpolating between adjacent sorted values when the rank falls between them. Your notebook treats positive results as losses, so it uses the upper tail. After selecting scenarios at or above that cutoff, `.mean()` gives the average loss across the selected scenarios. The built-in `max(0, ...)` floors the result at zero.

## User   

What do `how="left"`, `validate="one_to_one"`, and `.notna().all()` check when I join the SPX data?

## Assistant  

The left join keeps every scenario date from your scenario P&L table. `validate="one_to_one"` checks that the join key is unique on both sides. It still allows a scenario date to have no matching SPX row. The assertion with `.notna().all()` catches missing SPX values after the join.
