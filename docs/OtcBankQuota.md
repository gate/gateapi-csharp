
# Io.Gate.GateApi.Model.OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OwnerUid** | **string** | Original user UID owning the quota; it is not a client-selectable request parameter. | [optional] 
**TotalLimit** | **int** | Cumulative bank limit. | [optional] 
**TotalOccupiedCount** | **int** | Cumulative occupied count, including occupied pending review groups. | [optional] 
**ActiveLimit** | **int** | Concurrent approved-bank limit. | [optional] 
**ActiveCount** | **int** | Current number of approved logical bank groups. | [optional] 
**TotalRemaining** | **int** | Remaining cumulative capacity. | [optional] 
**ActiveRemaining** | **int** | Remaining concurrent capacity. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
