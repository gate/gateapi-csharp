
# Io.Gate.GateApi.Model.OtcBankMaterialViewFile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | Controlled reference that may only be submitted within the server-authorized scope. | [optional] 
**FileType** | **string** | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted. | [optional] 
**Name** | **string** | Material category name. | [optional] 
**FileName** | **string** | Display filename; historical files may use the object basename. | [optional] 
**Url** | **string** | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
