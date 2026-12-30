
# Io.Gate.GateApi.Model.OtcBankResubmitRequest

Omit unchanged bank fields so the server retains them. Never send a masked IBAN; provide the full value when changing it. Resubmission creates a new review round without reopening a terminal record.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankId** | **string** | Rejected record ID; use the rejected child application ID for a rejected supplement. | 
**ReviewVersion** | **long** | Latest version of the rejected application for resubmission; do not increment it locally. | 
**BankAccountName** | **string** | Bank account holder name in plain UTF-8. | [optional] 
**BankName** | **string** | Bank name | [optional] 
**BankCountry** | **string** | Bank country or region identifier. | [optional] 
**BankAddress** | **string** | Bank address | [optional] 
**Iban** | **string** | Full account number or IBAN, at least 8 characters; masked values are rejected. | [optional] 
**Swift** | **string** | Bank SWIFT/BIC. | [optional] 
**RemittanceLineNumber** | **string** | Routing number; may be empty. | [optional] 
**AgentBankName** | **string** | Intermediary bank name; may be empty. | [optional] 
**AgentBankSwift** | **string** | Intermediary bank SWIFT; may be empty. | [optional] 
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
