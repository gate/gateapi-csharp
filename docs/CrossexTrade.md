
# Io.Gate.GateApi.Model.CrossexTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserId** | **string** | User ID | [optional] 
**TransactionId** | **string** | filledrecordsID | [optional] 
**OrderId** | **string** | Order ID | [optional] 
**Text** | **string** | User Order ID | [optional] 
**Symbol** | **string** | Currency pair | [optional] 
**ExchangeType** | **string** | Trading venue. For a stock or ETF fill, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | [optional] 
**BusinessType** | **string** | Business type. The value is &#x60;STOCK&#x60; for a stock or &#x60;ETF&#x60; for an ETF. | [optional] 
**Side** | **string** | Buy/Sell Direction | [optional] 
**Qty** | **string** | Trading size | [optional] 
**Price** | **string** | Fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [optional] 
**FxRate** | **string** | Settlement exchange rate used for this stock or ETF fill, as a decimal string. The value is the amount of USDT per unit of the listing market&#39;s quote currency. This field may be absent from older fills. | [optional] 
**Fee** | **string** | Fee | [optional] 
**FeeCoin** | **string** | Fee currency | [optional] 
**FeeRate** | **string** | Fee Rate | [optional] 
**MatchRole** | **string** | Filled Role | [optional] 
**Rpnl** | **string** | Realized P&amp;L | [optional] 
**PositionMode** | **string** | Position Mode | [optional] 
**PositionSide** | **string** | Position Direction | [optional] 
**CreateTime** | **string** | Created time | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
