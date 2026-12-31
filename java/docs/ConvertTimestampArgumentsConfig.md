

# ConvertTimestampArgumentsConfig


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**onParseError** | **ConvertTimestampParseErrorMode** |  |  [optional] |
|**onTargetExists** | **OperationTargetExistsMode** |  |  [optional] |
|**sourceFormat** | **ConvertTimestampTimestampFormat** |  |  [optional] |
|**sourceFormatCustom** | **String** | Optional: Custom Go time layout (only if SourceFormat &#x3D; \&quot;custom\&quot;) |  [optional] |
|**sourceKey** | **String** | Required: JSONPath to source timestamp field |  [optional] |
|**sourceTimezone** | **String** | Optional: Source timezone (default: UTC) |  [optional] |
|**targetFormat** | **ConvertTimestampTimestampFormat** |  |  [optional] |
|**targetFormatCustom** | **String** | Optional: Custom target format (only if TargetFormat &#x3D; \&quot;custom\&quot;) |  [optional] |
|**targetKey** | **String** | Optional: Target field (if empty, overwrites SourceKey) |  [optional] |
|**targetTimezone** | **String** | Optional: Target timezone (default: UTC) |  [optional] |



