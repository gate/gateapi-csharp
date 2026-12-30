
# Io.Gate.GateApi.Model.OtcBankAgreement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Version** | **string** | Null if no agreement applies. If corporate-declaration-placeholder-v1 has no text, omit agreement fields when linking an account or submitting supplements. | [optional] 
**Title** | **string** | Agreement title in the current language; empty when configuration or translation is incomplete. | [optional] 
**Content** | **List&lt;string&gt;** | Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed. | [optional] 
**RequiresConfirmation** | **bool?** | A value of true means the user must explicitly accept the current agreement. A value of false means the agreement cannot be accepted now. Check pending_dependencies to distinguish a placeholder agreement whose fields may be omitted from a formal agreement that is pending. A value of null means no agreement applies. | [optional] 
**PendingDependencies** | **List&lt;string&gt;** | An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
