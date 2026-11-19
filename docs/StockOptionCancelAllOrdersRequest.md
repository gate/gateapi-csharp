
# Io.Gate.GateApi.Model.StockOptionCancelAllOrdersRequest

Filters for cancelling limit orders in bulk. side is 1 (sell) or 2 (buy); omit it to include both sides.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Underlying** | **string** | Option underlying symbol. Empty or omitted values disable underlying filtering. | [optional] 
**Symbol** | **string** | Option contract symbol. Empty or omitted values disable contract filtering. | [optional] 
**Side** | **StockOptionOrderListSide** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
