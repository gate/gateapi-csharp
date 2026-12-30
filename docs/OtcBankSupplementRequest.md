
# Io.Gate.GateApi.Model.OtcBankSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OriginalBankId** | **string** | Current original bank ID, not the rejected application ID. | 
**RequestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | 
**MaterialSchemaVersion** | **int** | 2&#x3D;categorized material schema. | [optional] 
**BankMaterials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**BindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**WithdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**AgreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**AgreementAccepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
