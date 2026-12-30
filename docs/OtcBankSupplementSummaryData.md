
# Io.Gate.GateApi.Model.OtcBankSupplementSummaryData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasPending** | **bool** | Whether supplementation currently requires user action. | [optional] 
**Count** | **int** | Number requiring user action. | [optional] 
**PendingCount** | **int** | Compatibility pending count from the same source as count. | [optional] 
**DeadlineAt** | **DateTime?** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**UpdateUrl** | **string** | Bank management or supplementation entry; may be empty if not configured. | [optional] 
**ErrorKey** | **string** | Business error identifier. | [optional] 
**MessageKey** | **string** | Translation key. | [optional] 
**MessageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**Limit** | **int** | Effective limit. | [optional] 
**Quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**AddBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**Errors** | **Dictionary&lt;string, string&gt;** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**PendingDependencies** | **List&lt;string&gt;** | Dependencies that are not ready. | [optional] 
**CurrentBankId** | **string** | Bank ID as a decimal string. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
