# Trade Execution Functions Documentation

The `trades.py` module contains functions for executing various types of trades within the backtesting framework. These functions handle the logic for buying, selling, short selling, and covering short positions.

## Functions

### `execute_buy(backtest: Backtest, price: float, numShares: int, valid_date: pd.Timestamp, trade_type: TradeType = TradeType.BUY) -> Holding`
Executes a buy trade and returns the resulting holding.

### `execute_sell(backtest: Backtest, price: float, numShares: int, valid_date: pd.Timestamp, trade_type: TradeType = TradeType.SELL) -> Holding`
Executes a sell trade and returns the resulting holding.

### `execute_market_buy(backtest: Backtest, numShares: int, valid_date: pd.Timestamp) -> Holding`
Executes a market buy trade and returns the resulting holding.

### `execute_market_sell(backtest: Backtest, numShares: int, valid_date: pd.Timestamp) -> Holding`
Executes a market sell trade and returns the resulting holding.

### `execute_short_sell(backtest: Backtest, price: float, numShares: int, valid_date: pd.Timestamp) -> Holding`
Executes a short sell trade and returns the resulting holding.

### `execute_short_cover(backtest: Backtest, price: float, numShares: int, valid_date: pd.Timestamp) -> Holding`
Executes a short cover trade and returns the resulting holding.

### `_execute_buy(self, price: float, numShares: int, valid_date: pd.Timestamp, trade_type: TradeType = TradeType.BUY) -> Holding`
Private method to execute a buy trade and return the resulting holding.

### `_execute_sell(self, price: float, numShares: int, valid_date: pd.Timestamp, trade_type: TradeType = TradeType.SELL) -> Holding`
Private method to execute a sell trade and return the resulting holding.

### `_execute_market_buy(self, numShares: int, valid_date: pd.Timestamp) -> Holding`
Private method to execute a market buy trade and return the resulting holding.

### `_execute_market_sell(self, numShares: int, valid_date: pd.Timestamp) -> Holding`
Private method to execute a market sell trade and return the resulting holding.

### `_execute_short_sell(self, price: float, numShares: int, valid_date: pd.Timestamp) -> Holding`
Private method to execute a short sell trade and return the resulting holding.

### `_execute_short_cover(self, price: float, numShares: int, valid_date: pd.Timestamp) -> Holding`
Private method to execute a short cover trade and return the resulting holding.
