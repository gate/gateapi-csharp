
# Io.Gate.GateApi.Model.CrossexPredictionOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserId** | **long** | User ID | [optional] 
**OrderId** | **long** | Order ID | [optional] 
**Text** | **string** | User-defined Order ID | [optional] 
**Symbol** | **string** | Market symbol | [optional] 
**Outcome** | **string** | Outcome (YES or NO) | [optional] 
**Side** | **string** | Order side (BUY or SELL) | [optional] 
**Type** | **string** | Order type (LIMIT or MARKET) | [optional] 
**Attribute** | **string** | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order) | [optional] 
**Qty** | **string** | Number of shares ordered | [optional] 
**QuoteQty** | **string** | Market buy amount | [optional] 
**Price** | **string** | Order price | [optional] 
**ExecutedQty** | **string** | Total shares filled | [optional] 
**ExecutedAvgPrice** | **string** | Average fill price | [optional] 
**ExecutedAmount** | **string** | Total value of fills | [optional] 
**TimeInForce** | **string** | Time in force | [optional] 
**State** | **string** | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL) | [optional] 
**Reason** | **string** | Reason for the order status | [optional] 
**LastExecutedQty** | **string** | Shares in the most recent fill | [optional] 
**LastExecutedPrice** | **string** | Price of the most recent fill | [optional] 
**LastExecutedAmount** | **string** | Value of the most recent fill | [optional] 
**Fee** | **string** | Fee | [optional] 
**FeeCoin** | **string** | Fee currency | [optional] 
**CreateTime** | **long** | Creation time in milliseconds | [optional] 
**UpdateTime** | **long** | Last update time in milliseconds | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
