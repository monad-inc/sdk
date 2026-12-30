# AwsConfigInventoryAuthConfig

Authentication method (IAM role or static credentials) and associated credentials.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**iam_role** | [**AwsConfigInventoryIAMRoleVariant**](AwsConfigInventoryIAMRoleVariant.md) |  | [optional] 
**static_credentials** | [**AwsConfigInventoryStaticCredentialsVariant**](AwsConfigInventoryStaticCredentialsVariant.md) |  | [optional] 
**type** | **str** |  | 

## Example

```python
from monad.models.aws_config_inventory_auth_config import AwsConfigInventoryAuthConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AwsConfigInventoryAuthConfig from a JSON string
aws_config_inventory_auth_config_instance = AwsConfigInventoryAuthConfig.from_json(json)
# print the JSON string representation of the object
print(AwsConfigInventoryAuthConfig.to_json())

# convert the object into a dict
aws_config_inventory_auth_config_dict = aws_config_inventory_auth_config_instance.to_dict()
# create an instance of AwsConfigInventoryAuthConfig from a dict
aws_config_inventory_auth_config_from_dict = AwsConfigInventoryAuthConfig.from_dict(aws_config_inventory_auth_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


