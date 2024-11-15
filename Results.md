# BacktestResult Class Documentation

The `BacktestResult` class encapsulates the results of a backtest, including the final portfolio value, the list of transactions, and the strategy used.

## Attributes

### `final_value: float`
The final value of the portfolio after the backtest.

### `transactions: List[Holding]`
A list of transactions executed during the backtest.

### `strategy: 'Strategy'`
The strategy used for the backtest.

## Methods

### `returns(self) -> pd.Series`
Calculates and returns the series of returns based on the transaction prices.
