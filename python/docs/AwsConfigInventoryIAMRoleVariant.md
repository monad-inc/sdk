# AwsConfigInventoryIAMRoleVariant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_arn** | **str** | ARN of the IAM role to assume. | 

## Example

```python
from monad.models.aws_config_inventory_iam_role_variant import AwsConfigInventoryIAMRoleVariant

# TODO update the JSON string below
json = "{}"
# create an instance of AwsConfigInventoryIAMRoleVariant from a JSON string
aws_config_inventory_iam_role_variant_instance = AwsConfigInventoryIAMRoleVariant.from_json(json)
# print the JSON string representation of the object
print(AwsConfigInventoryIAMRoleVariant.to_json())

# convert the object into a dict
aws_config_inventory_iam_role_variant_dict = aws_config_inventory_iam_role_variant_instance.to_dict()
# create an instance of AwsConfigInventoryIAMRoleVariant from a dict
aws_config_inventory_iam_role_variant_from_dict = AwsConfigInventoryIAMRoleVariant.from_dict(aws_config_inventory_iam_role_variant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


