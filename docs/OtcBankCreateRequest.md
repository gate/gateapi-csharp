
# Io.Gate.GateApi.Model.OtcBankCreateRequest

Provide the documents listed in requirements. KYC, country restrictions and limits still apply. Omit liveness_verification_id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankAccountName** | **string** | Bank account holder name in plain UTF-8. | 
**BankName** | **string** | Bank name | 
**BankCountry** | **string** | Bank country or region identifier. | 
**BankAddress** | **string** | Bank address | 
**Iban** | **string** | Full account number or IBAN, at least 8 characters; masked values are rejected. | 
**Swift** | **string** | Bank SWIFT/BIC. | 
**RemittanceLineNumber** | **string** | Routing number; may be empty. | [optional] 
**AgentBankName** | **string** | Intermediary bank name; may be empty. | [optional] 
**AgentBankSwift** | **string** | Intermediary bank SWIFT; may be empty. | [optional] 
**RequestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
**MaterialSchemaVersion** | **int** | 2&#x3D;categorized material schema. | [optional] 
**BankMaterials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**BindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**WithdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**AgreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**AgreementAccepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
