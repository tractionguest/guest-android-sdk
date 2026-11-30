# FlexFieldsApi

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getFlexFields**](FlexFieldsApi.md#getFlexFields) | **GET** /flex_fields | Get flex fields



## getFlexFields

> PaginatedFlexFieldsList getFlexFields(flexEntityTypes, flexEntityIds, limit, offset)

Get flex fields

Gets a list of [FlexField] entities, ordered by &#x60;sequence&#x60;. Empty unless the account has custom fields enabled and the user is an admin or may create invites. For a location&#39;s invite form, filter with &#x60;flex_entity_types&#x3D;DeviceConfiguration&#x60; and &#x60;flex_entity_ids&#x3D;&lt;location id&gt;&#x60;.

### Example

```java
// Import classes:
//import GuestSDK.FlexFieldsApi;

FlexFieldsApi apiInstance = new FlexFieldsApi();
String flexEntityTypes = null; // String | Comma-separated entity types to filter by: `DeviceConfiguration` (a location's invite form) or `ActivityPreference`.
String flexEntityIds = null; // String | Comma-separated IDs of the entities to filter by.
Integer limit = 50; // Integer | Limits the results to a specified number, defaults to 50
Integer offset = 0; // Integer | Offsets the results to a specified number, defaults to 0
try {
    PaginatedFlexFieldsList result = apiInstance.getFlexFields(flexEntityTypes, flexEntityIds, limit, offset);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling FlexFieldsApi#getFlexFields");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **flexEntityTypes** | **String**| Comma-separated entity types to filter by: &#x60;DeviceConfiguration&#x60; (a location&#39;s invite form) or &#x60;ActivityPreference&#x60;. | [optional] [default to null]
 **flexEntityIds** | **String**| Comma-separated IDs of the entities to filter by. | [optional] [default to null]
 **limit** | **Integer**| Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Integer**| Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedFlexFieldsList**](PaginatedFlexFieldsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

