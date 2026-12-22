
# Io.Gate.GateApi.Model.CrossexOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserId** | **string** | User ID | 
**OrderId** | **string** | Order ID | 
**Text** | **string** | Client-defined order ID. | 
**State** | **string** | Order status: &#x60;NEW&#x60;: validated locally, pending submission to the exchange &#x60;OPEN&#x60;: resting on the exchange order book &#x60;PARTIALLY_FILLED&#x60;: partially filled &#x60;FILLED&#x60;: fully filled &#x60;FAIL&#x60;: CrossEx validation failed; see &#x60;reason&#x60; &#x60;REJECT&#x60;: rejected by the exchange; see &#x60;reason&#x60; &#x60;CANCELLED&#x60;: cancelled | 
**Symbol** | **string** | Unique trading pair identifiers, e.g. &#x60;BINANCE_SPOT_BTC_USDT&#x60;, &#x60;BINANCE_FUTURE_BTC_USDT&#x60;. | 
**Side** | **string** | Side (&#x60;BUY&#x60; buy / &#x60;SELL&#x60; sell). | 
**Type** | **string** | Order type (&#x60;LIMIT&#x60; limit / &#x60;MARKET&#x60; market). | 
**Attribute** | **string** | Order attribute (&#x60;COMMON&#x60;: regular order, &#x60;LIQ&#x60;: liquidation takeover order, &#x60;REDUCE&#x60;: position reduction during liquidation, &#x60;ADL&#x60;: auto-deleveraging order, &#x60;SETTLEMENT&#x60;: delisting settlement order, &#x60;REBASE&#x60;: system-generated rebase order).  When a contract rebase converts a position, the system creates one order that closes the original position and one that opens the adjusted position. Both orders have status &#x60;FILLED&#x60; and attribute &#x60;REBASE&#x60;.  If the venue&#39;s rules only allow the original position to be closed, CrossEx does not open a replacement position automatically. The closing order has status &#x60;FILLED&#x60; and attribute &#x60;SETTLEMENT&#x60;. | 
**ExchangeType** | **string** | Trading venue (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, or &#x60;ASTER&#x60;). For stocks and ETFs, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | 
**BusinessType** | **string** | Business type (SPOT: spot / FUTURE: futures / MARGIN: margin / CONVERT: flash swap / STOCK: stocks / ETF: exchange-traded funds) | 
**Qty** | **string** | Order quantity in the base currency. | 
**QuoteQty** | **string** | Order quantity in the quote currency. | 
**Price** | **string** | Order price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | 
**TimeInForce** | **string** | Time-in-force policy (default: GTC; allowed values: GTC, IOC, FOK, POC, and RPI) | 
**ExecutedQty** | **string** | Filled base amount. | 
**ExecutedAmount** | **string** | Filled amount in the quote currency. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | 
**ExecutedAvgPrice** | **string** | Average fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | 
**FeeCoin** | **string** | Fee currency | 
**Fee** | **string** | Fee amount. | 
**ReduceOnly** | **string** | Reduce-only order (&#x60;\&quot;true\&quot;&#x60; or &#x60;\&quot;false\&quot;&#x60;). | 
**Leverage** | **string** | Order leverage multiplier. | 
**Reason** | **string** | Reason for an order failure or cancellation. A system-generated &#x60;REBASE&#x60; order uses this field for the position adjustment ratio, such as &#x60;POSITION_REBASE_RATIO&#x3D;10&#x60;. | 
**LastExecutedQty** | **string** | Base quantity of the latest fill. | 
**LastExecutedPrice** | **string** | Price of the latest fill. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | 
**LastExecutedAmount** | **string** | Amount of the latest fill. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | 
**PositionSide** | **string** | Position side (&#x60;NONE&#x60; one-way position / &#x60;LONG&#x60; long / &#x60;SHORT&#x60; short) | 
**CreateTime** | **string** | Created time | 
**UpdateTime** | **string** | Update time | 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
