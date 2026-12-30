# Io.Gate.GateApi.Api.CrossExPredictionApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListCrossexPredictionRuleSymbols**](CrossExPredictionApi.md#listcrossexpredictionrulesymbols) | **GET** /crossex/prediction/rule/symbols | List prediction market trading rules
[**GetCrossexFundAccount**](CrossExPredictionApi.md#getcrossexfundaccount) | **GET** /crossex/fund_accounts | Get prediction market account balances
[**CreateCrossexPredictionOrder**](CrossExPredictionApi.md#createcrossexpredictionorder) | **POST** /crossex/prediction/orders | Place a prediction market order
[**GetCrossexPredictionOrder**](CrossExPredictionApi.md#getcrossexpredictionorder) | **GET** /crossex/prediction/orders/{order_id} | Get a prediction market order
[**CancelCrossexPredictionOrder**](CrossExPredictionApi.md#cancelcrossexpredictionorder) | **DELETE** /crossex/prediction/orders/{order_id} | Cancel a prediction market order
[**ListCrossexPredictionOpenOrders**](CrossExPredictionApi.md#listcrossexpredictionopenorders) | **GET** /crossex/prediction/open_orders | List open prediction market orders
[**ListCrossexPredictionPositions**](CrossExPredictionApi.md#listcrossexpredictionpositions) | **GET** /crossex/prediction/positions | List current prediction market positions
[**ListCrossexPredictionHistoryOrders**](CrossExPredictionApi.md#listcrossexpredictionhistoryorders) | **GET** /crossex/prediction/history_orders | List historical prediction market orders
[**ListCrossexPredictionHistoryTrades**](CrossExPredictionApi.md#listcrossexpredictionhistorytrades) | **GET** /crossex/prediction/history_trades | List prediction market trades
[**ListCrossexPredictionHistoryPositions**](CrossExPredictionApi.md#listcrossexpredictionhistorypositions) | **GET** /crossex/prediction/history_positions | List historical prediction market positions
[**ListCrossexFundAccountBook**](CrossExPredictionApi.md#listcrossexfundaccountbook) | **GET** /crossex/fund_account_book | List prediction market account entries


<a name="listcrossexpredictionrulesymbols"></a>
# **ListCrossexPredictionRuleSymbols**
> List&lt;CrossexPredictionSymbolInfo&gt; ListCrossexPredictionRuleSymbols (string symbols = null)

List prediction market trading rules

Returns the market question, outcome names, asset IDs, trading increments, and minimum order requirements. Use the full symbol returned here when placing an order. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionRuleSymbolsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbols = "POLYMARKET_123456";  // string | Comma-separated list of market symbols. Omit this parameter to return all markets. (optional) 

            try
            {
                // List prediction market trading rules
                List<CrossexPredictionSymbolInfo> result = apiInstance.ListCrossexPredictionRuleSymbols(symbols);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionRuleSymbols: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Comma-separated list of market symbols. Omit this parameter to return all markets. | [optional] 

### Return type

[**List&lt;CrossexPredictionSymbolInfo&gt;**](CrossexPredictionSymbolInfo.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getcrossexfundaccount"></a>
# **GetCrossexFundAccount**
> CrossexFundAccount GetCrossexFundAccount ()

Get prediction market account balances

Returns the total and available balances for each currency in the current account. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetCrossexFundAccountExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);

            try
            {
                // Get prediction market account balances
                CrossexFundAccount result = apiInstance.GetCrossexFundAccount();
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.GetCrossexFundAccount: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CrossexFundAccount**](CrossexFundAccount.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="createcrossexpredictionorder"></a>
# **CreateCrossexPredictionOrder**
> CrossexOrderActionResponse CreateCrossexPredictionOrder (CrossexPredictionOrderRequest crossexPredictionOrderRequest)

Place a prediction market order

For a limit order, specify qty and price. The order value must be at least min_notional. For a market buy, specify the USDC amount in quote_qty. For a market sell, specify the number of shares in qty. After receiving the order ID, query the order to check its fill status. Rate limit: 100 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateCrossexPredictionOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var crossexPredictionOrderRequest = new CrossexPredictionOrderRequest(); // CrossexPredictionOrderRequest | 

            try
            {
                // Place a prediction market order
                CrossexOrderActionResponse result = apiInstance.CreateCrossexPredictionOrder(crossexPredictionOrderRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.CreateCrossexPredictionOrder: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossexPredictionOrderRequest** | [**CrossexPredictionOrderRequest**](CrossexPredictionOrderRequest.md)|  | 

### Return type

[**CrossexOrderActionResponse**](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Request accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getcrossexpredictionorder"></a>
# **GetCrossexPredictionOrder**
> CrossexPredictionOrder GetCrossexPredictionOrder (string orderId)

Get a prediction market order

Look up an open or historical order by system or client order ID. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetCrossexPredictionOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var orderId = "orderId_example";  // string | System order ID or client order ID (text)

            try
            {
                // Get a prediction market order
                CrossexPredictionOrder result = apiInstance.GetCrossexPredictionOrder(orderId);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.GetCrossexPredictionOrder: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| System order ID or client order ID (text) | 

### Return type

[**CrossexPredictionOrder**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="cancelcrossexpredictionorder"></a>
# **CancelCrossexPredictionOrder**
> CrossexOrderActionResponse CancelCrossexPredictionOrder (string orderId)

Cancel a prediction market order

Cancel an order that has not reached a final state. After the cancellation request is accepted, query the order to confirm its final status. Rate limit: 100 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CancelCrossexPredictionOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var orderId = "orderId_example";  // string | System order ID or client order ID (text)

            try
            {
                // Cancel a prediction market order
                CrossexOrderActionResponse result = apiInstance.CancelCrossexPredictionOrder(orderId);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.CancelCrossexPredictionOrder: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| System order ID or client order ID (text) | 

### Return type

[**CrossexOrderActionResponse**](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Request accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexpredictionopenorders"></a>
# **ListCrossexPredictionOpenOrders**
> List&lt;CrossexPredictionOrder&gt; ListCrossexPredictionOpenOrders (string symbol = null, string exchangeType = null)

List open prediction market orders

Returns orders that have not reached a final state. Filter by market or exchange. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionOpenOrdersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbol = "symbol_example";  // string | Market symbol, such as POLYMARKET_123456 (optional) 
            var exchangeType = "exchangeType_example";  // string | Exchange, such as POLYMARKET (optional) 

            try
            {
                // List open prediction market orders
                List<CrossexPredictionOrder> result = apiInstance.ListCrossexPredictionOpenOrders(symbol, exchangeType);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionOpenOrders: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **exchangeType** | **string**| Exchange, such as POLYMARKET | [optional] 

### Return type

[**List&lt;CrossexPredictionOrder&gt;**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexpredictionpositions"></a>
# **ListCrossexPredictionPositions**
> List&lt;CrossexPredictionPosition&gt; ListCrossexPredictionPositions (string symbol = null, string exchangeType = null)

List current prediction market positions

Returns only positions with a positive share balance, newest first by creation time. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionPositionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbol = "symbol_example";  // string | Market symbol, such as POLYMARKET_123456 (optional) 
            var exchangeType = "exchangeType_example";  // string | Exchange, such as POLYMARKET (optional) 

            try
            {
                // List current prediction market positions
                List<CrossexPredictionPosition> result = apiInstance.ListCrossexPredictionPositions(symbol, exchangeType);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionPositions: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **exchangeType** | **string**| Exchange, such as POLYMARKET | [optional] 

### Return type

[**List&lt;CrossexPredictionPosition&gt;**](CrossexPredictionPosition.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexpredictionhistoryorders"></a>
# **ListCrossexPredictionHistoryOrders**
> List&lt;CrossexPredictionOrder&gt; ListCrossexPredictionHistoryOrders (string symbol = null, long? orderId = null, string text = null, string attributes = null, long? from = null, long? to = null, int? page = null, int? limit = null)

List historical prediction market orders

All supplied filters apply together. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionHistoryOrdersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbol = "symbol_example";  // string | Market symbol, such as POLYMARKET_123456 (optional) 
            var orderId = 56;  // long? | System order ID (optional) 
            var text = "text_example";  // string | User-defined Order ID (optional) 
            var attributes = "attributes_example";  // string | Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. (optional) 
            var from = 56;  // long? | Start timestamp in milliseconds, inclusive (optional) 
            var to = 56;  // long? | End timestamp in milliseconds, inclusive (optional) 
            var page = 1;  // int? | Page number, starting from 1 (optional)  (default to 1)
            var limit = 100;  // int? | Records per page (optional)  (default to 100)

            try
            {
                // List historical prediction market orders
                List<CrossexPredictionOrder> result = apiInstance.ListCrossexPredictionHistoryOrders(symbol, orderId, text, attributes, from, to, page, limit);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionHistoryOrders: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **orderId** | **long?**| System order ID | [optional] 
 **text** | **string**| User-defined Order ID | [optional] 
 **attributes** | **string**| Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. | [optional] 
 **from** | **long?**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **long?**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int?**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int?**| Records per page | [optional] [default to 100]

### Return type

[**List&lt;CrossexPredictionOrder&gt;**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexpredictionhistorytrades"></a>
# **ListCrossexPredictionHistoryTrades**
> List&lt;CrossexPredictionTransaction&gt; ListCrossexPredictionHistoryTrades (string symbol = null, long? orderId = null, long? from = null, long? to = null, int? page = null, int? limit = null)

List prediction market trades

Returns the price, number of shares, fee, and realized PnL for each fill. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionHistoryTradesExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbol = "symbol_example";  // string | Market symbol, such as POLYMARKET_123456 (optional) 
            var orderId = 56;  // long? | System order ID (optional) 
            var from = 56;  // long? | Start timestamp in milliseconds, inclusive (optional) 
            var to = 56;  // long? | End timestamp in milliseconds, inclusive (optional) 
            var page = 1;  // int? | Page number, starting from 1 (optional)  (default to 1)
            var limit = 100;  // int? | Records per page (optional)  (default to 100)

            try
            {
                // List prediction market trades
                List<CrossexPredictionTransaction> result = apiInstance.ListCrossexPredictionHistoryTrades(symbol, orderId, from, to, page, limit);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionHistoryTrades: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **orderId** | **long?**| System order ID | [optional] 
 **from** | **long?**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **long?**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int?**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int?**| Records per page | [optional] [default to 100]

### Return type

[**List&lt;CrossexPredictionTransaction&gt;**](CrossexPredictionTransaction.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexpredictionhistorypositions"></a>
# **ListCrossexPredictionHistoryPositions**
> List&lt;CrossexPredictionPositionHistory&gt; ListCrossexPredictionHistoryPositions (string symbol = null, long? from = null, long? to = null, int? page = null, int? limit = null)

List historical prediction market positions

Returns records of partial and full position closures. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexPredictionHistoryPositionsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var symbol = "symbol_example";  // string | Market symbol, such as POLYMARKET_123456 (optional) 
            var from = 56;  // long? | Start timestamp in milliseconds, inclusive (optional) 
            var to = 56;  // long? | End timestamp in milliseconds, inclusive (optional) 
            var page = 1;  // int? | Page number, starting from 1 (optional)  (default to 1)
            var limit = 100;  // int? | Records per page (optional)  (default to 100)

            try
            {
                // List historical prediction market positions
                List<CrossexPredictionPositionHistory> result = apiInstance.ListCrossexPredictionHistoryPositions(symbol, from, to, page, limit);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexPredictionHistoryPositions: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **from** | **long?**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **long?**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int?**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int?**| Records per page | [optional] [default to 100]

### Return type

[**List&lt;CrossexPredictionPositionHistory&gt;**](CrossexPredictionPositionHistory.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listcrossexfundaccountbook"></a>
# **ListCrossexFundAccountBook**
> List&lt;CrossexFundAccountBook&gt; ListCrossexFundAccountBook (string coin = null, string statementType = null, long? from = null, long? to = null, int? page = null, int? limit = null)

List prediction market account entries

Returns the balance change and resulting balance for each entry. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListCrossexFundAccountBookExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new CrossExPredictionApi(config);
            var coin = "coin_example";  // string | Currency, such as USDC (optional) 
            var statementType = "statementType_example";  // string | Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. (optional) 
            var from = 56;  // long? | Start timestamp in milliseconds, inclusive (optional) 
            var to = 56;  // long? | End timestamp in milliseconds, inclusive (optional) 
            var page = 1;  // int? | Page number, starting from 1 (optional)  (default to 1)
            var limit = 100;  // int? | Records per page (optional)  (default to 100)

            try
            {
                // List prediction market account entries
                List<CrossexFundAccountBook> result = apiInstance.ListCrossexFundAccountBook(coin, statementType, from, to, page, limit);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling CrossExPredictionApi.ListCrossexFundAccountBook: " + e.Message);
                Debug.Print("Exception label: {0}, message: {1}", e.ErrorLabel, e.ErrorMessage);
                Debug.Print("Status Code: "+ e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Currency, such as USDC | [optional] 
 **statementType** | **string**| Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. | [optional] 
 **from** | **long?**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **long?**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int?**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int?**| Records per page | [optional] [default to 100]

### Return type

[**List&lt;CrossexFundAccountBook&gt;**](CrossexFundAccountBook.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

