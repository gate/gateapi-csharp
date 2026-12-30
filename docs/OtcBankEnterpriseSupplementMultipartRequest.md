
# Io.Gate.GateApi.Model.OtcBankEnterpriseSupplementMultipartRequest

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uid** | **string** |  | [optional] 
**BankId** | **string** |  | 
**Certificate** | **string** | Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] 
**ShareHolders** | **string** | Register of shareholders file content (multipart file field, binary/Base64) | [optional] 
**Passport** | **string** | Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] 
**ShareHoldingStructure** | **string** | Ownership structure chart file content (multipart file field, binary/Base64) | [optional] 
**FundsStatement** | **string** | Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] 
**Additional** | **string** | Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] 
**RelationshipProof** | **string** | Optional. JSON string of relationship_proof. | [optional] 
**SupplementType** | **string** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
**RequestId** | **string** | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
**MaterialSchemaVersion** | **int** | 2&#x3D;categorized material schema. | [optional] 
**BindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**WithdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**AgreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**AgreementAccepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
**BankMaterials** | **string** | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
