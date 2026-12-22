
# Io.Gate.GateApi.Model.Currency

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**_Currency** | **string** | Currency symbol | [optional] 
**Name** | **string** | Currency name | [optional] 
**Delisted** | **bool** | Whether currency is de-listed | [optional] 
**WithdrawDisabled** | **bool** | Whether currency&#39;s withdrawal is disabled (deprecated) | [optional] 
**WithdrawDelayed** | **bool** | Whether currency&#39;s withdrawal is delayed (deprecated) | [optional] 
**DepositDisabled** | **bool** | Whether currency&#39;s deposit is disabled (deprecated) | [optional] 
**TradeDisabled** | **bool** | Whether currency&#39;s trading is disabled | [optional] 
**FixedRate** | **string** | Fixed fee rate. Only for fixed rate currencies, not valid for normal currencies | [optional] 
**Chain** | **string** | The main chain corresponding to the coin | [optional] 
**Chains** | [**List&lt;SpotCurrencyChain&gt;**](SpotCurrencyChain.md) | All blockchains associated with this currency. | [optional] 
**TotalSupply** | **string** | Total supply | [optional] 
**MarketCap** | **string** | Market cap | [optional] 
**TokenizedSecurityInfo** | [**TokenizedSecurityInfo**](TokenizedSecurityInfo.md) |  | [optional] 
**Category** | **List&lt;string&gt;** | Currency categories - stocks: Stocks - metals: Metals - indices: Indices - forex: Forex - commodities: Commodities | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
