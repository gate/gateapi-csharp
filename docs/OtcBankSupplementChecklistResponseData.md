
# Io.Gate.GateApi.Model.OtcBankSupplementChecklistResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserType** | **string** | personal&#x3D;individual; enterprise&#x3D;enterprise. | 
**Items** | [**List&lt;OtcBankSupplementChecklistItem&gt;**](OtcBankSupplementChecklistItem.md) |  | 
**Quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**IsSameNameAccount** | **int?** | 0&#x3D;non-same-name; 1&#x3D;same-name; null&#x3D;no holder-name context. | [optional] 
**MaterialRuleVersion** | **string** | Current material-rule version. A fallback version does not establish submission readiness. | [optional] 
**SkipMaterialPage** | **bool** | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false. | [optional] 
**MaterialReuse** | [**OtcBankMaterialReuse**](OtcBankMaterialReuse.md) |  | [optional] 
**Agreement** | [**OtcBankAgreement**](OtcBankAgreement.md) |  | [optional] 
**Readiness** | [**OtcBankReadiness**](OtcBankReadiness.md) |  | [optional] 
**PendingDependencies** | **List&lt;string&gt;** | Pending dependencies. items&#x3D;[] does not mean that no materials are required. | [optional] 
**KycPendingItems** | **List&lt;string&gt;** | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness. | [optional] 
**Bank** | [**OtcBankComplianceDetail**](OtcBankComplianceDetail.md) |  | [optional] 
**ErrorKey** | **string** | Business error identifier. | [optional] 
**MessageKey** | **string** | Translation key. | [optional] 
**MessageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**Limit** | **int** | Effective limit. | [optional] 
**AddBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**Errors** | **Dictionary&lt;string, string&gt;** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**CurrentBankId** | **string** | Bank ID as a decimal string. | [optional] 
**SupplementType** | **string** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
