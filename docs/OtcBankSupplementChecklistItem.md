
# Io.Gate.GateApi.Model.OtcBankSupplementChecklistItem

Supplementary document item

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | Supplementary document submission description | [optional] 
**Code** | **string** | Checklist category: proof_account_opening &#x3D; proof of bank account opening; bank_statement &#x3D; bank statements for the last three months; address_proof &#x3D; proof of address; certificate &#x3D; business or registration evidence; hk_incorporation_certificate &#x3D; Hong Kong Certificate of Incorporation; share_holders &#x3D; director and shareholder evidence; hk_annual_return &#x3D; Hong Kong NAR1 or NNC1; passport &#x3D; director and shareholder identity evidence; share_holding_structure &#x3D; ownership chart; additional &#x3D; additional evidence; id_document_front &#x3D; legacy identity document front; id_document_back &#x3D; legacy identity document back; funds_statement &#x3D; legacy funds evidence. Do not automatically map the last three legacy categories to compliance categories. | [optional] 
**Required** | **bool** | true&#x3D;required; false&#x3D;optional; an omitted field means applicability is unresolved and must not be treated as false. | [optional] 
**Scope** | **string** | bank&#x3D;current bank; company&#x3D;company; account&#x3D;account identity. | [optional] 
**MinFiles** | **int?** | Minimum number of files; null when applicability is unresolved. | [optional] 
**MaxFiles** | **int** | At most 5 files per category. | [optional] 
**MinFileBytes** | **int** | At least 1 byte per file. | [optional] 
**MaxFileBytes** | **int** | At most 10485760 bytes (10MB) per file. | [optional] 
**AllowedFileTypes** | **List&lt;string&gt;** | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type. | [optional] 
**ReuseStatus** | **string** | available&#x3D;reusable; unavailable&#x3D;not reusable; pending&#x3D;reuse evidence is pending. | [optional] 
**ReusableFiles** | [**List&lt;OtcBankMaterialViewFile&gt;**](OtcBankMaterialViewFile.md) |  | [optional] 
**ReuseReason** | **string** | Reason for reuse availability or unavailability. | [optional] 
**Zh** | **string** | Chinese label for a legacy checklist item | [optional] 
**En** | **string** | English label for a legacy checklist item | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
