
# Io.Gate.GateApi.Model.CrossexAccountAsset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserId** | **string** | User ID | [optional] 
**Coin** | **string** | Currency | [optional] 
**ExchangeType** | **string** | Exchange | [optional] 
**Price** | **string** | Asset valuation price in USDT. Returns &#x60;\&quot;1\&quot;&#x60; for USDT. For other assets, returns the index price if available, or the latest price for the corresponding spot pair if no index price is available. | [optional] 
**Balance** | **string** | Balance | [optional] 
**Upnl** | **string** | Unrealized P&amp;L | [optional] 
**Equity** | **string** | Net margin equity for the currency | [optional] 
**FuturesInitialMargin** | **string** | Currency-specific futures initial margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**FuturesMaintenanceMargin** | **string** | Currency-specific futures maintenance margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**BorrowingInitialMargin** | **string** | Currency-specific margin trading initial margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**BorrowingMaintenanceMargin** | **string** | Currency-specific margin trading maintenance margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**AvailableBalance** | **string** | Available Balance | [optional] 
**Liability** | **string** | Liability for the currency. This value is populated only for USDT, USDC, or USD | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
