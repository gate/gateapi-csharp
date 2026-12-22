
# Io.Gate.GateApi.Model.InlineResponse200

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExchangeType** | **string** | Exchange | [optional] 
**SpotMakerFee** | **string** | spotMakerfee rate | 
**SpotTakerFee** | **string** | spotTakerfee rate | 
**SpotRpiMakerFee** | **string** | Spot RPI order maker fee rate | [optional] 
**FutureMakerFee** | **string** | contractMakerfee rate | 
**FutureTakerFee** | **string** | contractTakerfee rate | 
**FutureRpiMakerFee** | **string** | Futures RPI order maker fee rate | [optional] 
**SpecialFeeList** | [**List&lt;CrossexSpecialFee&gt;**](CrossexSpecialFee.md) | Special fee rates by trading pair. - Binance TradFi futures use a zero maker fee rate and half the user&#39;s futures taker fee rate. - Bybit TradFi futures use a zero maker fee rate. The taker fee rate is the user&#39;s futures taker fee rate multiplied by the configured factor. - Gate TradFi futures use the applicable VIP tier and fee configuration. Market-maker fee settings affect when the maker fee rate applies. - An entry may include &#x60;rpi_fee_rate&#x60; when the user is eligible for RPI and the trading pair supports it. | 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)
