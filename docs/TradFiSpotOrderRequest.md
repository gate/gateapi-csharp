
# Io.Gate.GateApi.Model.TradFiSpotOrderRequest

Place order request parameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Volume** | **string** | Order quantity | 
**Symbol** | **string** | Symbol | 
**Side** | **int** | Side (1&#x3D;sell, 2&#x3D;buy) | 
**PriceType** | **string** | Price type (market &#x3D; market order, limit &#x3D; limit order) | 
**TradingSession** | **string** | Trading session. Limit orders support only all, while market orders support only regular. | 
**TimeInForce** | **string** | Time in force. - day: Day order. | 
**Price** | **string** | Order price, used for limit orders | [optional] 
**ClientOrderId** | **string** | Client-defined order ID. Maximum length: 30 characters. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
