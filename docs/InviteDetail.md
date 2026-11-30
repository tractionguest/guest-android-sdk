

# InviteDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Integer** |  | 
**registration** | [**Registration**](Registration.md) |  |  [optional]
**mobileNumber** | **String** | Phone number |  [optional]
**emailTemplate** | [**EmailTemplate**](EmailTemplate.md) |  |  [optional]
**inviteWatchlist** | [**InviteWatchlist**](InviteWatchlist.md) |  |  [optional]
**notificationTriggers** | [**List&lt;NotificationTrigger&gt;**](NotificationTrigger.md) | List of scheduled notifications for an invite |  [optional]
**customFields** | [**List&lt;CustomField&gt;**](CustomField.md) |  |  [optional]
**flexValues** | [**List&lt;FlexValue&gt;**](FlexValue.md) | The invite&#39;s answers to its location&#39;s custom fields (FlexFields). |  [optional]
**watchlistColour** | [**WatchlistColourEnum**](#WatchlistColourEnum) |  |  [optional]
**location** | [**Location**](Location.md) |  |  [optional]
**hosts** | [**List&lt;Host&gt;**](Host.md) |  |  [optional]
**startDate** | [**Date**](Date.md) |  |  [optional]
**lastName** | **String** |  | 
**firstName** | **String** |  | 
**endDate** | [**Date**](Date.md) |  |  [optional]
**email** | **String** |  | 
**createdAt** | [**Date**](Date.md) |  |  [optional]
**company** | **String** |  |  [optional]
**checkedIn** | **Boolean** |  |  [optional]
**status** | [**StatusEnum**](#StatusEnum) | &#39;registered&#39; once the guest completed the registration portal form, otherwise &#39;invited&#39;. |  [optional]
**groupVisit** | [**GroupVisit**](GroupVisit.md) |  |  [optional]
**licensePlate** | **String** |  |  [optional]
**assignedStall** | [**AssignedStall**](AssignedStall.md) |  |  [optional]


## Enum: WatchlistColourEnum

Name | Value
---- | -----


## Enum: StatusEnum

Name | Value
---- | -----




