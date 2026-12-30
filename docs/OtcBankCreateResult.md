
# Io.Gate.GateApi.Model.OtcBankCreateResult

When code&#x3D;0, contains integer bank_id and integer status. On business failure, returns error_key, errors or other failure context; do not decode it as a successful creation result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankId** | **long** | New bank ID as a JSON integer, consistent across legacy and compliance flows. | [optional] 
**Status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] 
**SubmissionVersion** | **int** | Server-side submission round. | [optional] 
**Quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**ErrorKey** | **string** | Business error identifier. | [optional] 
**Errors** | **Dictionary&lt;string, string&gt;** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
