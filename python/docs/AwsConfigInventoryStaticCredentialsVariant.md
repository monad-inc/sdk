# AwsConfigInventoryStaticCredentialsVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**secret_key** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.aws_config_inventory_static_credentials_variant import AwsConfigInventoryStaticCredentialsVariant

# TODO update the JSON string below
json = "{}"
# create an instance of AwsConfigInventoryStaticCredentialsVariant from a JSON string
aws_config_inventory_static_credentials_variant_instance = AwsConfigInventoryStaticCredentialsVariant.from_json(json)
# print the JSON string representation of the object
print(AwsConfigInventoryStaticCredentialsVariant.to_json())

# convert the object into a dict
aws_config_inventory_static_credentials_variant_dict = aws_config_inventory_static_credentials_variant_instance.to_dict()
# create an instance of AwsConfigInventoryStaticCredentialsVariant from a dict
aws_config_inventory_static_credentials_variant_from_dict = AwsConfigInventoryStaticCredentialsVariant.from_dict(aws_config_inventory_static_credentials_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


