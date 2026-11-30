

# FlexField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Integer** |  | 
**flexEntityType** | [**FlexEntityTypeEnum**](#FlexEntityTypeEnum) |  | 
**flexEntityId** | **Integer** |  | 
**sequence** | **Integer** | The field&#39;s position on the form, ascending. | 
**required** | **Boolean** | Whether the location requires an answer. | 
**requiredCondition** | **String** | Makes the field required only while the condition is true, e.g. &#x60;flexFields[&#39;vehicle_type&#39;] &#x3D;&#x3D; &#39;Truck&#39;&#x60;. Conditions are joined with &#x60;&amp;&amp;&#x60; or &#x60;||&#x60;. Not evaluated by the server. |  [optional]
**hidden** | **Boolean** | A hidden field shows only while its &#x60;required_condition&#x60; is true; with no condition it never shows. |  [optional]
**allowedOptions** | **List&lt;String&gt;** | The options the current user may choose under their Audience Rules. Null allows every option. | 
**requiredByRule** | **Boolean** | Whether an Audience Rule requires the current user to answer, on top of &#x60;required&#x60;. | 
**flexDefinition** | [**FlexDefinition**](FlexDefinition.md) |  |  [optional]


## Enum: FlexEntityTypeEnum

Name | Value
---- | -----




