
# Io.Gate.GateApi.Model.SpotAccountBook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Balance change record ID | [optional] 
**Time** | **long** | The timestamp of the change (in milliseconds) | [optional] 
**Currency** | **string** | Currency changed | [optional] 
**Change** | **string** | Amount changed. Positive value means transferring in, while negative out | [optional] 
**Balance** | **string** | Balance after change | [optional] 
**Type** | **string** | Account change type; deprecated (see &#x60;code&#x60; for account change type encoding) | [optional] 
**Code** | **string** | Account change code. See [Account book codes](https://www.gate.com/docs/developers/apiv4/en/#accountbook-code). | [optional] 
**Text** | **string** | Additional information | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
