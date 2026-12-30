
# Io.Gate.GateApi.Model.OtcBankMutationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankId** | **string** | Bank ID as a decimal string. | [optional] 
**OriginalBankId** | **string** | Bank ID as a decimal string. | [optional] 
**CurrentBankId** | **string** | Bank ID as a decimal string. | [optional] 
**PreviousBankId** | **string** | Previous record replaced by an ordinary rejected-bank resubmission. | [optional] 
**Status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] 
**SubmissionVersion** | **int** | Server-side submission round. | [optional] 
**SupplementStatus** | **string** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] 
**Quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**ActivationPending** | **bool** | Whether both reviews passed but quota activation is pending. | [optional] 
**ActivationBlockReason** | **string** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] 
**DefaultBankId** | **string** | Default bank ID after the operation; null if absent. | [optional] 
**HasDefaultBank** | **bool** | Whether a default bank exists after the operation. | [optional] 
**DeleteTarget** | **string** | current_bank&#x3D;current bank; application&#x3D;supplement application; replaced_alias&#x3D;replaced old bank. | [optional] 
**ErrorKey** | **string** | Business error identifier. | [optional] 
**MessageKey** | **string** | Translation key. | [optional] 
**MessageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**Limit** | **int** | Effective limit. | [optional] 
**AddBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**Errors** | **Dictionary&lt;string, string&gt;** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**PendingDependencies** | **List&lt;string&gt;** | Dependencies that are not ready. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
