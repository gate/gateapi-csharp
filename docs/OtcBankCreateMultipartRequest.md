
# Io.Gate.GateApi.Model.OtcBankCreateMultipartRequest

Form request for adding a bank account. In the compliance flow, send bank_materials as a serialized JSON object in a single form field. When submitting proof of account opening in the legacy flow, upload documentation_file directly or submit both documentation_file_key and file_type from the pre-upload flow. API bank creation is exempt from address-proof and liveness checks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankAccountName** | **string** | Bank account holder name in plain UTF-8. | 
**BankName** | **string** |  | 
**BankCountry** | **string** |  | 
**BankAddress** | **string** |  | 
**Iban** | **string** |  | 
**Swift** | **string** |  | 
**RemittanceLineNumber** | **string** |  | [optional] 
**AgentBankName** | **string** |  | [optional] 
**AgentBankSwift** | **string** |  | [optional] 
**DocumentationFile** | **string** | Multipart direct upload; mutually exclusive with documentation_file_key | [optional] 
**DocumentationFileKey** | **string** | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] 
**FileType** | **string** | Required when using documentation_file_key; plaintext MIME or its base64 | [optional] 
**RequestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
**MaterialSchemaVersion** | **int** | 2&#x3D;categorized material schema. | [optional] 
**BankMaterials** | **string** | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] 
**BindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**WithdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**AgreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**AgreementAccepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
