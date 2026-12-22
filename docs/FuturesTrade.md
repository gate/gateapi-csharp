
# Io.Gate.GateApi.Model.FuturesTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **long** | Fill ID | [optional] 
**CreateTime** | **double** | Fill Time | [optional] 
**CreateTimeMs** | **double** | Trade time, with millisecond precision to 3 decimal places | [optional] 
**CreateTimeUs** | **long** | Trade time as a Unix timestamp in microseconds. Returned only when the &#x60;timeUnit&#x60; request header is &#x60;microsecond&#x60;; otherwise omitted | [optional] 
**Contract** | **string** | Futures contract | [optional] 
**Size** | **string** | Trading size | [optional] 
**Price** | **string** | Trade price (quote currency) | [optional] 
**IsInternal** | **bool** | Deprecated | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
