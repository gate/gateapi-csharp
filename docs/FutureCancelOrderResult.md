
# Io.Gate.GateApi.Model.FutureCancelOrderResult

Order cancellation result

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Order ID | [optional] 
**UserId** | **long** | User ID | [optional] 
**Succeeded** | **bool** | Whether cancellation succeeded | [optional] 
**Message** | **string** | Error description when cancellation fails, empty if successful | [optional] 
**Contract** | **string** | Futures contract identifier. Returned on successful cancellation. If cancellation fails, the field is empty or omitted. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
