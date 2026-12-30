
# Io.Gate.GateApi.Model.OtcStableCoinOrderDetail

Online stablecoin order details with amounts and exchange rate scaled by 10^8

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **long** | Order ID | 
**Uid** | **long** | User ID | [optional] 
**TradeNo** | **string** | Transaction reference number | 
**Source** | **string** | Order Origin | [optional] 
**PayCoin** | **string** | Payment currency | 
**GetCoin** | **string** | Received currency | 
**PayAmount** | **string** | Payment amount as a string scaled by 10^8 | 
**GetAmount** | **string** | Receive amount as a string scaled by 10^8 | 
**ActualGetAmount** | **string** | Actual amount delivered as a string scaled by 10^8. May be null before delivery. | [optional] 
**Rate** | **string** | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount. | 
**Status** | **string** | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed) | 
**TransferStatus** | **string** | Raw transfer status, such as DONE or TRANSFER_REFUND | [optional] 
**ClientOrderId** | **string** | Conversion order ID | [optional] 
**PaidTime** | **string** | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment. | [optional] 
**CreateTime** | **string** | Creation time in YYYY-MM-DD HH:mm:ss format | 
**UpdateTime** | **string** | Last update time in YYYY-MM-DD HH:mm:ss format. May be null. | [optional] 
**OrderType** | **string** | Order type. Always the string 1 for online orders. | 
**OrderTypeText** | **string** | Order type label. Always Online for online orders. | 
**MerchantOrderId** | **string** | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
