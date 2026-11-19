
# Io.Gate.GateApi.Model.StockOptionClosePositionRequest

&#x60;order_type&#x60; is optional. Omitted or empty values close at market; only &#x60;market&#x60; and &#x60;limit&#x60; are supported.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Symbol** | **string** | Option contract symbol to close, with an available position. | 
**Quantity** | **string** | Quantity to close as a positive decimal string. Must not exceed the available position and must satisfy the contract&#39;s minimum, maximum and quantity increment rules. | 
**OrderType** | **StockOptionOrderType** |  | [optional] 
**Price** | **string** | Positive limit closing price as a plain decimal string, up to 64 characters, without scientific notation. Ignored for market closing orders. | [optional] 
**ClientOrderId** | **string** | Custom closing order identifier. Generated automatically when omitted or whitespace-only. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
