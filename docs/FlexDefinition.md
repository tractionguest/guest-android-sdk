

# FlexDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Integer** |  | 
**keyName** | **String** | The unique name of the definition within the account. | 
**label** | **String** | The question as shown on the form. Falls back to &#x60;key_name&#x60; when blank. |  [optional]
**description** | **String** |  |  [optional]
**active** | **Boolean** |  | 
**fieldType** | [**FieldTypeEnum**](#FieldTypeEnum) | &#x60;text_input&#x60; takes free text; &#x60;select_input&#x60; takes one of &#x60;configuration.options&#x60;. |  [optional]
**configuration** | [**FlexDefinitionConfiguration**](FlexDefinitionConfiguration.md) |  |  [optional]


## Enum: FieldTypeEnum

Name | Value
---- | -----




