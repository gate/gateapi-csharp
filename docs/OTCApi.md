# Io.Gate.GateApi.Api.OTCApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateOtcQuote**](OTCApi.md#createotcquote) | **POST** /otc/quote | Fiat and stablecoin quote
[**CreateOtcOrder**](OTCApi.md#createotcorder) | **POST** /otc/order/create | Create fiat order
[**CreateStableCoinOrder**](OTCApi.md#createstablecoinorder) | **POST** /otc/stable_coin/order/create | Create stablecoin order
[**GetBankListInnerPath**](OTCApi.md#getbanklistinnerpath) | **GET** /otc/bank/list | Get user bank card list
[**CreateOtcBank**](OTCApi.md#createotcbank) | **POST** /otc/bank/create | Create bank card
[**DeleteOtcBank**](OTCApi.md#deleteotcbank) | **POST** /otc/bank/delete | Delete bank card
[**SetDefaultOtcBank**](OTCApi.md#setdefaultotcbank) | **POST** /otc/bank/set_default | Set default bank card
[**GetOtcBankSupplementChecklist**](OTCApi.md#getotcbanksupplementchecklist) | **GET** /otc/bank/bank_supplement_checklist | Query the checklist of materials to supplement for a bank card
[**SubmitOtcBankPersonalSupplement**](OTCApi.md#submitotcbankpersonalsupplement) | **POST** /otc/bank/personal/bank_supplement | Submit Bank Card Supplement Materials (Personal)
[**SubmitOtcBankEnterpriseSupplement**](OTCApi.md#submitotcbankenterprisesupplement) | **POST** /otc/bank/enterprise/bank_supplement | Submit Bank Card Supplement Materials (Enterprise)
[**GetOtcBankRequirements**](OTCApi.md#getotcbankrequirements) | **GET** /otc/bank/requirements | Query bank compliance requirements and quota
[**GetOtcBankDetail**](OTCApi.md#getotcbankdetail) | **GET** /otc/bank/detail | Query bank details and categorized materials
[**GetOtcBankSupplementSummary**](OTCApi.md#getotcbanksupplementsummary) | **GET** /otc/bank/supplement_summary | Query pending bank supplementation
[**SubmitOtcBankComplianceSupplement**](OTCApi.md#submitotcbankcompliancesupplement) | **POST** /otc/bank/supplement | Submit bank compliance supplementation
[**ResubmitOtcBank**](OTCApi.md#resubmitotcbank) | **POST** /otc/bank/resubmit | Resubmit a rejected bank application
[**CreateOtcUploadPreUpload**](OTCApi.md#createotcuploadpreupload) | **POST** /otc/upload/pre_upload | Pre-upload file (temporary bucket)
[**MarkOtcOrderPaid**](OTCApi.md#markotcorderpaid) | **POST** /otc/order/paid | Mark fiat order as paid (deposit confirmation)
[**CancelOtcOrder**](OTCApi.md#cancelotcorder) | **POST** /otc/order/cancel | Fiat order cancellation
[**ListOtcOrders**](OTCApi.md#listotcorders) | **GET** /otc/order/list | Fiat order list
[**ListStableCoinOrders**](OTCApi.md#liststablecoinorders) | **GET** /otc/stable_coin/order/list | Stablecoin order list
[**GetStableCoinOrderDetail**](OTCApi.md#getstablecoinorderdetail) | **GET** /otc/stable_coin/order/detail | Stablecoin order details
[**GetOtcOrderDetail**](OTCApi.md#getotcorderdetail) | **GET** /otc/order/detail | Fiat order details


<a name="createotcquote"></a>
# **CreateOtcQuote**
> OtcQuoteResponse CreateOtcQuote (OtcQuoteRequest otcQuoteRequest)

Fiat and stablecoin quote

Get a fiat or stablecoin quote. Supports PAY and GET. When Global compliance is enabled, a fiat quote checks the bank account only if create_quote_token=1 and the settlement method requires a bank account. If bank_id is omitted or set to 0, the server may check the default bank account it selects.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateOtcQuoteExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcQuoteRequest = new OtcQuoteRequest(); // OtcQuoteRequest | 

            try
            {
                // Fiat and stablecoin quote
                OtcQuoteResponse result = apiInstance.CreateOtcQuote(otcQuoteRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CreateOtcQuote: " + e.Message);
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
 **otcQuoteRequest** | [**OtcQuoteRequest**](OtcQuoteRequest.md)|  | 

### Return type

[**OtcQuoteResponse**](OtcQuoteResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="createotcorder"></a>
# **CreateOtcOrder**
> OtcOrderCreateResponse CreateOtcOrder (OtcOrderRequest otcOrderRequest)

Create fiat order

Create a fiat order. Use BUY for deposits and SELL for withdrawals. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. If FX confirmation times out, look up the order using the original ID. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`. Bank eligibility is checked again when required. If the account has been replaced and the bank details are unchanged, you can still use the previous ID. Otherwise, select the account again and request a new quote.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateOtcOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Create fiat order
                OtcOrderCreateResponse result = apiInstance.CreateOtcOrder(new OtcOrderRequest(type: "BUY", side: "FIAT", cryptoCurrency: "USDT", fiatCurrency: "USD", cryptoAmount: "299700", fiatAmount: "300000", bankId: "2", quoteToken: "YOUR_QUOTE_TOKEN", merchantOrderId: "FIAT-265"));
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CreateOtcOrder: " + e.Message);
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
 **otcOrderRequest** | [**OtcOrderRequest**](OtcOrderRequest.md)|  | 

### Return type

[**OtcOrderCreateResponse**](OtcOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="createstablecoinorder"></a>
# **CreateStableCoinOrder**
> OtcStableCoinOrderCreateResponse CreateStableCoinOrder (OtcStableCoinOrderRequest otcStableCoinOrderRequest)

Create stablecoin order

Create a stablecoin order. All request body fields except `promotion_code` and `merchant_order_id` are required. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateStableCoinOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Create stablecoin order
                OtcStableCoinOrderCreateResponse result = apiInstance.CreateStableCoinOrder(new OtcStableCoinOrderRequest(payCoin: "USDT", getCoin: "USDC", payAmount: "1000", getAmount: "999", side: "PAY", quoteToken: "YOUR_QUOTE_TOKEN", merchantOrderId: "SC-82"));
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CreateStableCoinOrder: " + e.Message);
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
 **otcStableCoinOrderRequest** | [**OtcStableCoinOrderRequest**](OtcStableCoinOrderRequest.md)|  | 

### Return type

[**OtcStableCoinOrderCreateResponse**](OtcStableCoinOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Stablecoin order created successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getbanklistinnerpath"></a>
# **GetBankListInnerPath**
> OtcBankListResponse GetBankListInnerPath (string iban = null, string bankName = null, int? isSameNameAccount = null)

Get user bank card list

List the bank cards you can select when placing an order. The list includes review status, available actions and limits. Query the bank account details to view attachments. Filter by full IBAN or bank name. If you specify both, a card must match both filters. Blank values are ignored. If no cards match, `data.lists` is an empty array. Use `is_same_name_account` to filter by whether the account holder name matches. **Default card**: The `is_default` field identifies the default card (1). No separate call to the deprecated default card endpoint is needed.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetBankListInnerPathExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Get user bank card list
                OtcBankListResponse result = apiInstance.GetBankListInnerPath(iban: "GB82 WEST 12345698765432", bankName: "example");
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetBankListInnerPath: " + e.Message);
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
 **iban** | **string**| Full IBAN, up to 128 bytes. Matching ignores whitespace and case. | [optional] 
 **bankName** | **string**| Bank name substring, up to 255 characters. Matching ignores case and leading or trailing whitespace. | [optional] 
 **isSameNameAccount** | **int?**| 0&#x3D;non-same-name only; 1&#x3D;same-name only; omitted&#x3D;all. | [optional] 

### Return type

[**OtcBankListResponse**](OtcBankListResponse.md)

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

<a name="createotcbank"></a>
# **CreateOtcBank**
> OtcBankCreateResponse CreateOtcBank (string bankAccountName, string bankName, string bankCountry, string bankAddress, string iban, string swift, string remittanceLineNumber = null, string agentBankName = null, string agentBankSwift = null, string documentationFile = null, string documentationFileKey = null, string fileType = null, string requestId = null, int? materialSchemaVersion = null, string bankMaterials = null, string bindingReason = null, string withdrawalRelationship = null, string agreementVersion = null, bool? agreementAccepted = null)

Create bank card

Same-name accounts require proof of account opening and statements for the last three months. API linking requires no proof of address or liveness check. Omit agreement fields when the placeholder requires no confirmation.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateOtcBankExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankAccountName = "bankAccountName_example";  // string | Bank account holder name in plain UTF-8.
            var bankName = "bankName_example";  // string | 
            var bankCountry = "bankCountry_example";  // string | 
            var bankAddress = "bankAddress_example";  // string | 
            var iban = "iban_example";  // string | 
            var swift = "swift_example";  // string | 
            var remittanceLineNumber = "remittanceLineNumber_example";  // string |  (optional) 
            var agentBankName = "agentBankName_example";  // string |  (optional) 
            var agentBankSwift = "agentBankSwift_example";  // string |  (optional) 
            var documentationFile = "documentationFile_example";  // string | Multipart direct upload; mutually exclusive with documentation_file_key (optional) 
            var documentationFileKey = "documentationFileKey_example";  // string | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) (optional) 
            var fileType = "fileType_example";  // string | Required when using documentation_file_key; plaintext MIME or its base64 (optional) 
            var requestId = "requestId_example";  // string | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. (optional) 
            var materialSchemaVersion = "materialSchemaVersion_example";  // int? | 2=categorized material schema. (optional) 
            var bankMaterials = "bankMaterials_example";  // string | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. (optional) 
            var bindingReason = "bindingReason_example";  // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional) 
            var withdrawalRelationship = "withdrawalRelationship_example";  // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional) 
            var agreementVersion = "agreementVersion_example";  // string | Send agreement.version only when requires_confirmation=true. (optional) 
            var agreementAccepted = true;  // bool? | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional) 

            try
            {
                // Create bank card
                OtcBankCreateResponse result = apiInstance.CreateOtcBank(bankAccountName, bankName, bankCountry, bankAddress, iban, swift, remittanceLineNumber, agentBankName, agentBankSwift, documentationFile, documentationFileKey, fileType, requestId, materialSchemaVersion, bankMaterials, bindingReason, withdrawalRelationship, agreementVersion, agreementAccepted);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CreateOtcBank: " + e.Message);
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
 **bankAccountName** | **string**| Bank account holder name in plain UTF-8. | 
 **bankName** | **string**|  | 
 **bankCountry** | **string**|  | 
 **bankAddress** | **string**|  | 
 **iban** | **string**|  | 
 **swift** | **string**|  | 
 **remittanceLineNumber** | **string**|  | [optional] 
 **agentBankName** | **string**|  | [optional] 
 **agentBankSwift** | **string**|  | [optional] 
 **documentationFile** | **string**| Multipart direct upload; mutually exclusive with documentation_file_key | [optional] 
 **documentationFileKey** | **string**| Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] 
 **fileType** | **string**| Required when using documentation_file_key; plaintext MIME or its base64 | [optional] 
 **requestId** | **string**| Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
 **materialSchemaVersion** | **int?**| 2&#x3D;categorized material schema. | [optional] 
 **bankMaterials** | **string**| JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] 
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreementAccepted** | **bool?**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

### Return type

[**OtcBankCreateResponse**](OtcBankCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Limit errors return 71101801 or 71101802. Unsupported bank regions return 71101806. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="deleteotcbank"></a>
# **DeleteOtcBank**
> OtcActionResponse DeleteOtcBank (OtcBankIdRequest otcBankIdRequest)

Delete bank card

Delete a bank account when permitted, including the default account.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class DeleteOtcBankExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcBankIdRequest = new OtcBankIdRequest(); // OtcBankIdRequest | 

            try
            {
                // Delete bank card
                OtcActionResponse result = apiInstance.DeleteOtcBank(otcBankIdRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.DeleteOtcBank: " + e.Message);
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
 **otcBankIdRequest** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Deleting a replaced account returns 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="setdefaultotcbank"></a>
# **SetDefaultOtcBank**
> OtcActionResponse SetDefaultOtcBank (OtcBankIdRequest otcBankIdRequest)

Set default bank card

Set a bank account as the default if allowed_actions includes set_default.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class SetDefaultOtcBankExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcBankIdRequest = new OtcBankIdRequest(); // OtcBankIdRequest | 

            try
            {
                // Set default bank card
                OtcActionResponse result = apiInstance.SetDefaultOtcBank(otcBankIdRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.SetDefaultOtcBank: " + e.Message);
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
 **otcBankIdRequest** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Set successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getotcbanksupplementchecklist"></a>
# **GetOtcBankSupplementChecklist**
> OtcBankSupplementChecklistResponse GetOtcBankSupplementChecklist (string bankId, string supplementType = null)

Query the checklist of materials to supplement for a bank card

Get the required documents by original bank_id. Use user_type to select the personal or enterprise endpoint.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetOtcBankSupplementChecklistExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankId = "bankId_example";  // string | ID of the original bank account, from the id field in the bank account list.
            var supplementType = "supplementType_example";  // string |  (optional) 

            try
            {
                // Query the checklist of materials to supplement for a bank card
                OtcBankSupplementChecklistResponse result = apiInstance.GetOtcBankSupplementChecklist(bankId, supplementType);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetOtcBankSupplementChecklist: " + e.Message);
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
 **bankId** | **string**| ID of the original bank account, from the id field in the bank account list. | 
 **supplementType** | **string**|  | [optional] 

### Return type

[**OtcBankSupplementChecklistResponse**](OtcBankSupplementChecklistResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="submitotcbankpersonalsupplement"></a>
# **SubmitOtcBankPersonalSupplement**
> OtcActionResponse SubmitOtcBankPersonalSupplement (string bankId, string idDocumentFront = null, string idDocumentBack = null, string addressProof = null, string relationshipProof = null, string supplementType = null, string requestId = null, int? materialSchemaVersion = null, string bindingReason = null, string withdrawalRelationship = null, string agreementVersion = null, bool? agreementAccepted = null, string bankMaterials = null)

Submit Bank Card Supplement Materials (Personal)

Submit documents for a personal bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class SubmitOtcBankPersonalSupplementExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankId = "bankId_example";  // string | 
            var idDocumentFront = "idDocumentFront_example";  // string | ID document front-side file content (multipart file field, binary/Base64) (optional) 
            var idDocumentBack = "idDocumentBack_example";  // string | ID document back-side file content (multipart file field, binary/Base64) (optional) 
            var addressProof = "addressProof_example";  // string | Proof-of-address file content (multipart file field, binary/Base64) (optional) 
            var relationshipProof = "relationshipProof_example";  // string | Optional. JSON string of relationship_proof. (optional) 
            var supplementType = "supplementType_example";  // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. (optional) 
            var requestId = "requestId_example";  // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. (optional) 
            var materialSchemaVersion = "materialSchemaVersion_example";  // int? | 2=categorized material schema. (optional) 
            var bindingReason = "bindingReason_example";  // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional) 
            var withdrawalRelationship = "withdrawalRelationship_example";  // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional) 
            var agreementVersion = "agreementVersion_example";  // string | Send agreement.version only when requires_confirmation=true. (optional) 
            var agreementAccepted = true;  // bool? | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional) 
            var bankMaterials = "bankMaterials_example";  // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. (optional) 

            try
            {
                // Submit Bank Card Supplement Materials (Personal)
                OtcActionResponse result = apiInstance.SubmitOtcBankPersonalSupplement(bankId, idDocumentFront, idDocumentBack, addressProof, relationshipProof, supplementType, requestId, materialSchemaVersion, bindingReason, withdrawalRelationship, agreementVersion, agreementAccepted, bankMaterials);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.SubmitOtcBankPersonalSupplement: " + e.Message);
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
 **bankId** | **string**|  | 
 **idDocumentFront** | **string**| ID document front-side file content (multipart file field, binary/Base64) | [optional] 
 **idDocumentBack** | **string**| ID document back-side file content (multipart file field, binary/Base64) | [optional] 
 **addressProof** | **string**| Proof-of-address file content (multipart file field, binary/Base64) | [optional] 
 **relationshipProof** | **string**| Optional. JSON string of relationship_proof. | [optional] 
 **supplementType** | **string**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
 **requestId** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
 **materialSchemaVersion** | **int?**| 2&#x3D;categorized material schema. | [optional] 
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreementAccepted** | **bool?**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
 **bankMaterials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="submitotcbankenterprisesupplement"></a>
# **SubmitOtcBankEnterpriseSupplement**
> OtcActionResponse SubmitOtcBankEnterpriseSupplement (string bankId, string uid = null, string certificate = null, string shareHolders = null, string passport = null, string shareHoldingStructure = null, string fundsStatement = null, string additional = null, string relationshipProof = null, string supplementType = null, string requestId = null, int? materialSchemaVersion = null, string bindingReason = null, string withdrawalRelationship = null, string agreementVersion = null, bool? agreementAccepted = null, string bankMaterials = null)

Submit Bank Card Supplement Materials (Enterprise)

Submit documents for an enterprise bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class SubmitOtcBankEnterpriseSupplementExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankId = "bankId_example";  // string | 
            var uid = "uid_example";  // string |  (optional) 
            var certificate = "certificate_example";  // string | Business license / registration certificate file content (multipart file field, binary/Base64) (optional) 
            var shareHolders = "shareHolders_example";  // string | Register of shareholders file content (multipart file field, binary/Base64) (optional) 
            var passport = "passport_example";  // string | Legal representative / shareholder passport file content (multipart file field, binary/Base64) (optional) 
            var shareHoldingStructure = "shareHoldingStructure_example";  // string | Ownership structure chart file content (multipart file field, binary/Base64) (optional) 
            var fundsStatement = "fundsStatement_example";  // string | Proof-of-funds file content (multipart file field, binary/Base64, optional) (optional) 
            var additional = "additional_example";  // string | Other supplementary material file content (multipart file field, binary/Base64, optional) (optional) 
            var relationshipProof = "relationshipProof_example";  // string | Optional. JSON string of relationship_proof. (optional) 
            var supplementType = "supplementType_example";  // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. (optional) 
            var requestId = "requestId_example";  // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. (optional) 
            var materialSchemaVersion = "materialSchemaVersion_example";  // int? | 2=categorized material schema. (optional) 
            var bindingReason = "bindingReason_example";  // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional) 
            var withdrawalRelationship = "withdrawalRelationship_example";  // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional) 
            var agreementVersion = "agreementVersion_example";  // string | Send agreement.version only when requires_confirmation=true. (optional) 
            var agreementAccepted = true;  // bool? | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional) 
            var bankMaterials = "bankMaterials_example";  // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. (optional) 

            try
            {
                // Submit Bank Card Supplement Materials (Enterprise)
                OtcActionResponse result = apiInstance.SubmitOtcBankEnterpriseSupplement(bankId, uid, certificate, shareHolders, passport, shareHoldingStructure, fundsStatement, additional, relationshipProof, supplementType, requestId, materialSchemaVersion, bindingReason, withdrawalRelationship, agreementVersion, agreementAccepted, bankMaterials);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.SubmitOtcBankEnterpriseSupplement: " + e.Message);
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
 **bankId** | **string**|  | 
 **uid** | **string**|  | [optional] 
 **certificate** | **string**| Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] 
 **shareHolders** | **string**| Register of shareholders file content (multipart file field, binary/Base64) | [optional] 
 **passport** | **string**| Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] 
 **shareHoldingStructure** | **string**| Ownership structure chart file content (multipart file field, binary/Base64) | [optional] 
 **fundsStatement** | **string**| Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] 
 **additional** | **string**| Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] 
 **relationshipProof** | **string**| Optional. JSON string of relationship_proof. | [optional] 
 **supplementType** | **string**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
 **requestId** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
 **materialSchemaVersion** | **int?**| 2&#x3D;categorized material schema. | [optional] 
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreementAccepted** | **bool?**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
 **bankMaterials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getotcbankrequirements"></a>
# **GetOtcBankRequirements**
> OtcBankRequirementsResponse GetOtcBankRequirements (string bankId = null, string bankAccountName = null)

Query bank compliance requirements and quota

When adding a bank account, first call this endpoint without parameters to check your quota. An empty data.items array at this step does not mean that no documents are required. Then pass the account holder name in plain UTF-8 text as bank_account_name to retrieve the required documents and agreement. To supplement an existing account, pass its bank_id to retrieve the documents already on file.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetOtcBankRequirementsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankId = "1001";  // string | Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. (optional) 
            var bankAccountName = "bankAccountName_example";  // string | Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. (optional) 

            try
            {
                // Query bank compliance requirements and quota
                OtcBankRequirementsResponse result = apiInstance.GetOtcBankRequirements(bankId, bankAccountName);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetOtcBankRequirements: " + e.Message);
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
 **bankId** | **string**| Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. | [optional] 
 **bankAccountName** | **string**| Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. | [optional] 

### Return type

[**OtcBankRequirementsResponse**](OtcBankRequirementsResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. New account limits return 71101801 or 71101802. Existing account queries remain available. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getotcbankdetail"></a>
# **GetOtcBankDetail**
> OtcBankDetailResponse GetOtcBankDetail (string bankId)

Query bank details and categorized materials

Get bank details and documents by category. Account fields are returned directly in data.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetOtcBankDetailExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var bankId = "1001";  // string | ID of the bank account to retrieve, from the id field in the bank account list.

            try
            {
                // Query bank details and categorized materials
                OtcBankDetailResponse result = apiInstance.GetOtcBankDetail(bankId);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetOtcBankDetail: " + e.Message);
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
 **bankId** | **string**| ID of the bank account to retrieve, from the id field in the bank account list. | 

### Return type

[**OtcBankDetailResponse**](OtcBankDetailResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OTC business response. Inspect code; HTTP 200 does not imply business success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="getotcbanksupplementsummary"></a>
# **GetOtcBankSupplementSummary**
> OtcBankSupplementSummaryResponse GetOtcBankSupplementSummary ()

Query pending bank supplementation

Get the count and deadline for bank accounts awaiting additional information from the user. Applications under review are excluded. Read data.has_pending only when code=0. A value of false means no records currently require additional information.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetOtcBankSupplementSummaryExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Query pending bank supplementation
                OtcBankSupplementSummaryResponse result = apiInstance.GetOtcBankSupplementSummary();
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetOtcBankSupplementSummary: " + e.Message);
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

[**OtcBankSupplementSummaryResponse**](OtcBankSupplementSummaryResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OTC business response. Inspect code; HTTP 200 does not imply business success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="submitotcbankcompliancesupplement"></a>
# **SubmitOtcBankComplianceSupplement**
> OtcBankMutationResponse SubmitOtcBankComplianceSupplement (OtcBankSupplementRequest otcBankSupplementRequest)

Submit bank compliance supplementation

Pass the original bank account ID as original_bank_id to submit supporting documents and explanations. You cannot change the bank details. The new account replaces the original one after both compliance and channel approval.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class SubmitOtcBankComplianceSupplementExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcBankSupplementRequest = new OtcBankSupplementRequest(); // OtcBankSupplementRequest | 

            try
            {
                // Submit bank compliance supplementation
                OtcBankMutationResponse result = apiInstance.SubmitOtcBankComplianceSupplement(otcBankSupplementRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.SubmitOtcBankComplianceSupplement: " + e.Message);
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
 **otcBankSupplementRequest** | [**OtcBankSupplementRequest**](OtcBankSupplementRequest.md)|  | 

### Return type

[**OtcBankMutationResponse**](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="resubmitotcbank"></a>
# **ResubmitOtcBank**
> OtcBankMutationResponse ResubmitOtcBank (OtcBankResubmitRequest otcBankResubmitRequest)

Resubmit a rejected bank application

Pass the bank_id of the rejected application and the latest review_version. If a request for additional documents was rejected, use the ID of that rejected submission. Omit iban if the account number is unchanged. Otherwise, provide the full account number.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ResubmitOtcBankExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcBankResubmitRequest = new OtcBankResubmitRequest(); // OtcBankResubmitRequest | 

            try
            {
                // Resubmit a rejected bank application
                OtcBankMutationResponse result = apiInstance.ResubmitOtcBank(otcBankResubmitRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.ResubmitOtcBank: " + e.Message);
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
 **otcBankResubmitRequest** | [**OtcBankResubmitRequest**](OtcBankResubmitRequest.md)|  | 

### Return type

[**OtcBankMutationResponse**](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="createotcuploadpreupload"></a>
# **CreateOtcUploadPreUpload**
> OtcUploadPreUploadResponse CreateOtcUploadPreUpload (OtcUploadPreUploadRequest otcUploadPreUploadRequest)

Pre-upload file (temporary bucket)

Get temporary upload credentials. Post fields unchanged to url, add file last (1 byte to 10 MB), then submit the business request after upload.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CreateOtcUploadPreUploadExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcUploadPreUploadRequest = new OtcUploadPreUploadRequest(); // OtcUploadPreUploadRequest | 

            try
            {
                // Pre-upload file (temporary bucket)
                OtcUploadPreUploadResponse result = apiInstance.CreateOtcUploadPreUpload(otcUploadPreUploadRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CreateOtcUploadPreUpload: " + e.Message);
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
 **otcUploadPreUploadRequest** | [**OtcUploadPreUploadRequest**](OtcUploadPreUploadRequest.md)|  | 

### Return type

[**OtcUploadPreUploadResponse**](OtcUploadPreUploadResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Pre-upload credentials issued successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="markotcorderpaid"></a>
# **MarkOtcOrderPaid**
> OtcActionResponse MarkOtcOrderPaid (OtcMarkOrderPaidRequest otcMarkOrderPaidRequest)

Mark fiat order as paid (deposit confirmation)

Mark a fiat buy order as paid (deposit confirmation). **A user payment receipt must be uploaded**: `payment_receipt_file_key` is required; supported formats are jpg / jpeg / png / pdf, with a maximum size of 10 MB per file (validated jointly by the service and gateway). The compatible field name `payment_receipt` depends on the gateway and production contract. The persisted field is `otc_trade_record.payment_receipt_file_key`. The Pay Inner path is `POST .../pay/order_set_paid` (which commonly identifies orders by `client_order_id`); the Inner path corresponding to this OpenAPI operation, `POST /order/paid`, still primarily uses `order_id`. If the gateway standardizes on the merchant order ID, follow the gateway documentation.  **Recommended pre-upload flow**: first call `POST /otc/upload/pre_upload` (`scene=general`) and upload directly to the temporary bucket, then pass the returned **base64 `file_key` unchanged** (do not decode) to this endpoint. The service validates the uid and object existence before moving the object to the production bucket. A cross-user key returns `Invalid parameters file_key`; an object that has not been uploaded returns `Invalid parameters file not uploaded`. The legacy flow using a base64 key for an object uploaded directly to the production bucket remains supported.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class MarkOtcOrderPaidExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var otcMarkOrderPaidRequest = new OtcMarkOrderPaidRequest(); // OtcMarkOrderPaidRequest | 

            try
            {
                // Mark fiat order as paid (deposit confirmation)
                OtcActionResponse result = apiInstance.MarkOtcOrderPaid(otcMarkOrderPaidRequest);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.MarkOtcOrderPaid: " + e.Message);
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
 **otcMarkOrderPaidRequest** | [**OtcMarkOrderPaidRequest**](OtcMarkOrderPaidRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The order has been marked as paid |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="cancelotcorder"></a>
# **CancelOtcOrder**
> OtcActionResponse CancelOtcOrder (string orderId)

Fiat order cancellation

Cancel fiat order

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class CancelOtcOrderExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var orderId = "orderId_example";  // string | Order ID

            try
            {
                // Fiat order cancellation
                OtcActionResponse result = apiInstance.CancelOtcOrder(orderId);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.CancelOtcOrder: " + e.Message);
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
 **orderId** | **string**| Order ID | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Order cancelled successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a name="listotcorders"></a>
# **ListOtcOrders**
> OtcOrderListResponse ListOtcOrders (string type = null, string fiatCurrency = null, string cryptoCurrency = null, string startTime = null, string endTime = null, string status = null, string pn = null, string ps = null)

Fiat order list

Query the fiat order list with filters such as type, currency, time range, and status

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListOtcOrdersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var type = "type_example";  // string | BUY for on-ramp, SELL for off-ramp (optional) 
            var fiatCurrency = "fiatCurrency_example";  // string | Fiat currency (optional) 
            var cryptoCurrency = "cryptoCurrency_example";  // string | Digital currency (optional) 
            var startTime = "startTime_example";  // string | starttime   for example : 2025-09-09 (optional) 
            var endTime = "endTime_example";  // string | endtime  for example :2025-09-09 (optional) 
            var status = "status_example";  // string | DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed (optional) 
            var pn = "pn_example";  // string | Page number (optional) 
            var ps = "ps_example";  // string | Number of items per page (optional) 

            try
            {
                // Fiat order list
                OtcOrderListResponse result = apiInstance.ListOtcOrders(type, fiatCurrency, cryptoCurrency, startTime, endTime, status, pn, ps);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.ListOtcOrders: " + e.Message);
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
 **type** | **string**| BUY for on-ramp, SELL for off-ramp | [optional] 
 **fiatCurrency** | **string**| Fiat currency | [optional] 
 **cryptoCurrency** | **string**| Digital currency | [optional] 
 **startTime** | **string**| starttime   for example : 2025-09-09 | [optional] 
 **endTime** | **string**| endtime  for example :2025-09-09 | [optional] 
 **status** | **string**| DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed | [optional] 
 **pn** | **string**| Page number | [optional] 
 **ps** | **string**| Number of items per page | [optional] 

### Return type

[**OtcOrderListResponse**](OtcOrderListResponse.md)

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

<a name="liststablecoinorders"></a>
# **ListStableCoinOrders**
> OtcStableCoinOrderListResponse ListStableCoinOrders (string pageSize = null, string pageNumber = null, string coinName = null, string startTime = null, string endTime = null, string status = null)

Stablecoin order list

Query stablecoin order list with filtering by currency, time range, status, etc.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class ListStableCoinOrdersExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);
            var pageSize = "10";  // string | Number of records per page (optional) 
            var pageNumber = "1";  // string | Page number (optional) 
            var coinName = "USDT";  // string | ordercurrency (optional) 
            var startTime = "startTime_example";  // string | Start Time (optional) 
            var endTime = "endTime_example";  // string | End time (optional) 
            var status = "status_example";  // string | Status: PROCESSING: in progress / DONE：completed / FAILED: failed (optional) 

            try
            {
                // Stablecoin order list
                OtcStableCoinOrderListResponse result = apiInstance.ListStableCoinOrders(pageSize, pageNumber, coinName, startTime, endTime, status);
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.ListStableCoinOrders: " + e.Message);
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
 **pageSize** | **string**| Number of records per page | [optional] 
 **pageNumber** | **string**| Page number | [optional] 
 **coinName** | **string**| ordercurrency | [optional] 
 **startTime** | **string**| Start Time | [optional] 
 **endTime** | **string**| End time | [optional] 
 **status** | **string**| Status: PROCESSING: in progress / DONE：completed / FAILED: failed | [optional] 

### Return type

[**OtcStableCoinOrderListResponse**](OtcStableCoinOrderListResponse.md)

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

<a name="getstablecoinorderdetail"></a>
# **GetStableCoinOrderDetail**
> OtcStableCoinOrderDetailResponse GetStableCoinOrderDetail (long? orderId = null, string merchantOrderId = null)

Stablecoin order details

Retrieve one online stablecoin order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. For example, if the creation response was lost, use `GET /otc/stable_coin/order/detail?merchant_order_id=SC-82`. The Flash Swap ID, `client_order_id`, cannot be used for this query. The strings `pay_amount`, `get_amount`, `actual_get_amount` and `rate` are scaled by 10^8. Divide each by 10^8 for the actual value. The order list returns display values. Before funds are issued, `actual_get_amount` may be null. No conversion is needed in that case. A response with `code=0` indicates a successful query. The order status is `PROCESSING` (in progress), `DONE` (completed) or `FAILED` (failed). The `transfer_status` field retains the raw transfer status.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetStableCoinOrderDetailExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Stablecoin order details
                OtcStableCoinOrderDetailResponse result = apiInstance.GetStableCoinOrderDetail(merchantOrderId: "SC-82");
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetStableCoinOrderDetail: " + e.Message);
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
 **orderId** | **long?**| Platform order ID from data.order_id in the creation response or data.lists[].id in the order list. Specify this or merchant_order_id. | [optional] 
 **merchantOrderId** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] 

### Return type

[**OtcStableCoinOrderDetailResponse**](OtcStableCoinOrderDetailResponse.md)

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

<a name="getotcorderdetail"></a>
# **GetOtcOrderDetail**
> OtcOrderDetailResponse GetOtcOrderDetail (string orderId = null, string merchantOrderId = null, int? orderType = null)

Fiat order details

Retrieve a fiat order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. Only online orders support lookup by merchant order ID, for example `GET /otc/order/detail?merchant_order_id=FIAT-265`. Omit `order_type` or set it to `1` for this lookup.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using Io.Gate.GateApi.Api;
using Io.Gate.GateApi.Client;
using Io.Gate.GateApi.Model;

namespace Example
{
    public class GetOtcOrderDetailExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.gateio.ws/api/v4";
            config.SetGateApiV4KeyPair("YOUR_API_KEY", "YOUR_API_SECRET");

            var apiInstance = new OTCApi(config);

            try
            {
                // Fiat order details
                OtcOrderDetailResponse result = apiInstance.GetOtcOrderDetail(merchantOrderId: "FIAT-265");
                Debug.WriteLine(result);
            }
            catch (GateApiException e)
            {
                Debug.Print("Exception when calling OTCApi.GetOtcOrderDetail: " + e.Message);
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
 **orderId** | **string**| Platform order ID. Specify this or merchant_order_id. | [optional] 
 **merchantOrderId** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] 
 **orderType** | **int?**| Order type. 1 for online, 2 for offline. When querying by merchant order ID, omit this parameter or use 1. | [optional] [default to 1]

### Return type

[**OtcOrderDetailResponse**](OtcOrderDetailResponse.md)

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

