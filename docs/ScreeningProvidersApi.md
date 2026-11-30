# ScreeningProvidersApi

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createScreeningProvider**](ScreeningProvidersApi.md#createScreeningProvider) | **POST** /screening_providers | Connect a ScreeningProvider
[**deleteScreeningProvider**](ScreeningProvidersApi.md#deleteScreeningProvider) | **DELETE** /screening_providers/{screening_provider_id} | Disconnect a ScreeningProvider
[**getScreeningProvider**](ScreeningProvidersApi.md#getScreeningProvider) | **GET** /screening_providers/{screening_provider_id} | Get a ScreeningProvider
[**getScreeningProviders**](ScreeningProvidersApi.md#getScreeningProviders) | **GET** /screening_providers | List all ScreeningProviders
[**getScreeningProvidersUsage**](ScreeningProvidersApi.md#getScreeningProvidersUsage) | **GET** /screening_providers/usage | Read ScreeningProvider credit usage
[**updateScreeningProvider**](ScreeningProvidersApi.md#updateScreeningProvider) | **PUT** /screening_providers/{screening_provider_id} | Update a ScreeningProvider



## createScreeningProvider

> ScreeningProvider createScreeningProvider(screeningProviderCreateParams, idempotencyKey)

Connect a ScreeningProvider

Connects a &#x60;ScreeningProvider&#x60; by creating the integration with its settings. Only the supported screening provider &#x60;type_id&#x60; values are accepted.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
ScreeningProviderCreateParams screeningProviderCreateParams = {"type_id":3,"integration_settings":[{"field_name":"username","field_value":"vc-user"},{"field_name":"password","field_value":"vc-secret"}]}; // ScreeningProviderCreateParams | The `ScreeningProvider` to connect
String idempotencyKey = null; // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored
try {
    ScreeningProvider result = apiInstance.createScreeningProvider(screeningProviderCreateParams, idempotencyKey);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#createScreeningProvider");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **screeningProviderCreateParams** | [**ScreeningProviderCreateParams**](ScreeningProviderCreateParams.md)| The &#x60;ScreeningProvider&#x60; to connect |
 **idempotencyKey** | **String**| An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] [default to null]

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## deleteScreeningProvider

> deleteScreeningProvider(screeningProviderId, idempotencyKey)

Disconnect a ScreeningProvider

Disconnects a &#x60;ScreeningProvider&#x60;, removing the integration and its settings.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
String screeningProviderId = null; // String | 
String idempotencyKey = null; // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored
try {
    apiInstance.deleteScreeningProvider(screeningProviderId, idempotencyKey);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#deleteScreeningProvider");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **screeningProviderId** | **String**|  | [default to null]
 **idempotencyKey** | **String**| An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] [default to null]

### Return type

null (empty response body)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getScreeningProvider

> ScreeningProvider getScreeningProvider(screeningProviderId)

Get a ScreeningProvider

Gets the details of a single instance of a &#x60;ScreeningProvider&#x60;.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
String screeningProviderId = null; // String | 
try {
    ScreeningProvider result = apiInstance.getScreeningProvider(screeningProviderId);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#getScreeningProvider");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **screeningProviderId** | **String**|  | [default to null]

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getScreeningProviders

> PaginatedScreeningProvidersList getScreeningProviders(limit, offset)

List all ScreeningProviders

Gets a list of the account&#39;s connected &#x60;ScreeningProvider&#x60; entities.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
Integer limit = null; // Integer | Limits the results to a specified number, defaults to 50
Integer offset = null; // Integer | Offsets the results to a specified number, defaults to 0
try {
    PaginatedScreeningProvidersList result = apiInstance.getScreeningProviders(limit, offset);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#getScreeningProviders");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **Integer**| Limits the results to a specified number, defaults to 50 | [optional] [default to null]
 **offset** | **Integer**| Offsets the results to a specified number, defaults to 0 | [optional] [default to null]

### Return type

[**PaginatedScreeningProvidersList**](PaginatedScreeningProvidersList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getScreeningProvidersUsage

> ScreeningProvidersUsageList getScreeningProvidersUsage()

Read ScreeningProvider credit usage

Reads Guard Dog credit usage for each of the account&#39;s connected credit-consuming &#x60;ScreeningProvider&#x60; entities. Credits are billed against a contract-level pool shared by every provider on the same credential, so providers sharing one credential report identical figures. Not paginated.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
try {
    ScreeningProvidersUsageList result = apiInstance.getScreeningProvidersUsage();
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#getScreeningProvidersUsage");
    e.printStackTrace();
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ScreeningProvidersUsageList**](ScreeningProvidersUsageList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## updateScreeningProvider

> ScreeningProvider updateScreeningProvider(screeningProviderId, screeningProviderUpdateParams, idempotencyKey)

Update a ScreeningProvider

Updates the settings of a connected &#x60;ScreeningProvider&#x60;.

### Example

```java
// Import classes:
//import GuestSDK.ScreeningProvidersApi;

ScreeningProvidersApi apiInstance = new ScreeningProvidersApi();
String screeningProviderId = null; // String | 
ScreeningProviderUpdateParams screeningProviderUpdateParams = {"integration_settings":[{"field_name":"username","field_value":"new-vc-user"}]}; // ScreeningProviderUpdateParams | The screening provider settings to update
String idempotencyKey = null; // String | An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it's submitted. We store idempotency keys for only 24 hours. Any `Idempotency-Key` shorter than 10 characters will be ignored
try {
    ScreeningProvider result = apiInstance.updateScreeningProvider(screeningProviderId, screeningProviderUpdateParams, idempotencyKey);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ScreeningProvidersApi#updateScreeningProvider");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **screeningProviderId** | **String**|  | [default to null]
 **screeningProviderUpdateParams** | [**ScreeningProviderUpdateParams**](ScreeningProviderUpdateParams.md)| The screening provider settings to update |
 **idempotencyKey** | **String**| An optional idempotency key to allow for repeat API requests. Any API request with this key will only be executed once, no matter how many times it&#39;s submitted. We store idempotency keys for only 24 hours. Any &#x60;Idempotency-Key&#x60; shorter than 10 characters will be ignored | [optional] [default to null]

### Return type

[**ScreeningProvider**](ScreeningProvider.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

