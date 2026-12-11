

# SqsS3BaseKeyFilter

Optional filter applied to each S3 object key. Useful when a single prefix holds multiple object types distinguished by a token in the file name (e.g. Redshift audit logs: \"connectionlog\" vs \"useractivitylog\"). The \"none\" variant processes every key.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**filter** | [**KeyFilterFilterVariant**](KeyFilterFilterVariant.md) |  |  [optional] |
|**type** | **KeyFilterKeyFilterType** |  |  |



