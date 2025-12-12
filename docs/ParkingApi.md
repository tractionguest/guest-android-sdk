# ParkingApi

All URIs are relative to *https://us.tractionguest.com/api/v3*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getParkingLotAvailableStalls**](ParkingApi.md#getParkingLotAvailableStalls) | **GET** /parking_lots/{parking_lot_id}/available_stalls | Get available stalls for stall type
[**getParkingLots**](ParkingApi.md#getParkingLots) | **GET** /parking_lots | Get parking lots
[**getParkingStalls**](ParkingApi.md#getParkingStalls) | **GET** /parking_lots/{parking_lot_id}/parking_stalls | Get stalls of parking lot



## getParkingLotAvailableStalls

> List&lt;ParkingLotAvailableStalls&gt; getParkingLotAvailableStalls(parkingLotId, stallType, startDate, endDate, timezone)

Get available stalls for stall type

Gets a list of [ParkingLotAvailableStalls] entities.

### Example

```java
// Import classes:
//import GuestSDK.ParkingApi;

ParkingApi apiInstance = new ParkingApi();
String parkingLotId = null; // String | 
String stallType = null; // String | The type of stall to filter by. E.g., 'Compact', 'Standard', 'Electric', 'Handicapped'
Date startDate = null; // Date | The start date to filter by. E.g., '2024-06-13T15:30:00'
Date endDate = null; // Date | The end date to filter by. E.g., '2024-06-13T15:30:00'
String timezone = null; // String | The IANA timezone to be used if not provided in both start_date and end_date. E.g., 'America/Vancouver'
try {
    List<ParkingLotAvailableStalls> result = apiInstance.getParkingLotAvailableStalls(parkingLotId, stallType, startDate, endDate, timezone);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ParkingApi#getParkingLotAvailableStalls");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parkingLotId** | **String**|  | [default to null]
 **stallType** | **String**| The type of stall to filter by. E.g., &#39;Compact&#39;, &#39;Standard&#39;, &#39;Electric&#39;, &#39;Handicapped&#39; | [default to null]
 **startDate** | **Date**| The start date to filter by. E.g., &#39;2024-06-13T15:30:00&#39; | [default to null]
 **endDate** | **Date**| The end date to filter by. E.g., &#39;2024-06-13T15:30:00&#39; | [default to null]
 **timezone** | **String**| The IANA timezone to be used if not provided in both start_date and end_date. E.g., &#39;America/Vancouver&#39; | [optional] [default to null]

### Return type

[**List&lt;ParkingLotAvailableStalls&gt;**](ParkingLotAvailableStalls.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getParkingLots

> PaginatedParkingLotsList getParkingLots(limit, offset)

Get parking lots

Gets a list of [ParkingLot] entities.

### Example

```java
// Import classes:
//import GuestSDK.ParkingApi;

ParkingApi apiInstance = new ParkingApi();
Integer limit = 50; // Integer | Limits the results to a specified number, defaults to 50
Integer offset = 0; // Integer | Offsets the results to a specified number, defaults to 0
try {
    PaginatedParkingLotsList result = apiInstance.getParkingLots(limit, offset);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ParkingApi#getParkingLots");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **Integer**| Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Integer**| Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedParkingLotsList**](PaginatedParkingLotsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getParkingStalls

> PaginatedParkingStallsList getParkingStalls(parkingLotId, limit, offset)

Get stalls of parking lot

Gets a list of [ParkingStall] entities.

### Example

```java
// Import classes:
//import GuestSDK.ParkingApi;

ParkingApi apiInstance = new ParkingApi();
String parkingLotId = null; // String | 
Integer limit = 50; // Integer | Limits the results to a specified number, defaults to 50
Integer offset = 0; // Integer | Offsets the results to a specified number, defaults to 0
try {
    PaginatedParkingStallsList result = apiInstance.getParkingStalls(parkingLotId, limit, offset);
    System.out.println(result);
} catch (ApiException e) {
    System.err.println("Exception when calling ParkingApi#getParkingStalls");
    e.printStackTrace();
}
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **parkingLotId** | **String**|  | [default to null]
 **limit** | **Integer**| Limits the results to a specified number, defaults to 50 | [optional] [default to 50]
 **offset** | **Integer**| Offsets the results to a specified number, defaults to 0 | [optional] [default to 0]

### Return type

[**PaginatedParkingStallsList**](PaginatedParkingStallsList.md)

### Authorization

[TractionGuestAuth](../README.md#TractionGuestAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

