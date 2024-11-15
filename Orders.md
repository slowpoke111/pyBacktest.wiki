# Order Management Functions Documentation

The `orders.py` module contains functions for managing orders within the backtesting framework. These functions handle the logic for submitting and canceling orders.

## Functions

### `cancel_order(backtest: Backtest, order_index: int) -> bool`
Cancels an order by its index in the pending orders list.

### `submit_gtc_order(backtest: Backtest, tradeType: TradeType, numShares: int, targetPrice: float) -> Order`
Submits a Good-Till-Canceled (GTC) order.
