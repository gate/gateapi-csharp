
# Io.Gate.GateApi.Model.StockOptionOrderHistoryListItem

Finished orders, including only filled, cancelled and rejected terminal orders.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrderId** | **string** | Order ID. | [optional] 
**Symbol** | **string** | Full option contract symbol. | [optional] 
**SymbolDisplay** | **string** | Option contract name for display. | [optional] 
**Underlying** | **string** | Option underlying symbol. | [optional] 
**Side** | **StockOptionOrderSide** |  | [optional] 
**OrderType** | **StockOptionOrderType** |  | [optional] 
**Status** | **int** | Historical order status: - 3: Filled. - 4: Cancelled; the order may have been partially filled. - 5: Rejected. | [optional] 
**StatusDesc** | **string** | Human-readable order status description in the requested language. | [optional] 
**TimeInForce** | **StockOptionTimeInForce** |  | [optional] 
**Quantity** | **string** | Order quantity. | [optional] 
**FilledQuantity** | **string** | Filled quantity. | [optional] 
**Price** | **string** | Order price. | [optional] 
**TimeSetup** | **long** | Order creation time. | [optional] 
**AvgFillPrice** | **string** | Average fill price. | [optional] 
**Fee** | **string** | Trading fee. | [optional] 
**TimeDone** | **long** | Order completion time. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
