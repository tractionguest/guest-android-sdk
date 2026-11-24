

# ScreeningProviderUsage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**screeningProviderId** | **Integer** | The screening provider integration the usage belongs to | 
**typeId** | **Integer** | The provider type identifier | 
**available** | **Boolean** | Whether usage could be read for this provider | 
**provider** | **String** | Guard Dog&#39;s name for the provider: &#x60;clear&#x60; for Risk Insights, &#x60;checkr&#x60; for Checkr | 
**creditsUsed** | **Integer** | Credits consumed in the current contract period | 
**creditsRemaining** | **Integer** | Credits left in the current contract period, null when unlimited | 
**creditsPurchased** | **Integer** | Credits purchased for the current contract period, null when unlimited | 
**creditsStartDate** | **String** | First day of the current contract period | 
**creditsEndDate** | **String** | Last day of the current contract period | 




