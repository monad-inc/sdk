# AwsConfigInventorySettingsConfig

AWS Config Inventory settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auth_config** | [**AwsConfigInventoryAuthConfig**](AwsConfigInventoryAuthConfig.md) |  | [optional] 
**cron** | **str** | Cron string for scheduling the ingest of your input. eg: &#x60;0 0 * * *&#x60; - Daily at midnight, or &#x60;*/15 * * * *&#x60; - Every 15 minutes | [optional] 
**region** | **str** | The AWS region to query AWS Config in. | 
**resource_types** | **List[str]** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.aws_config_inventory_settings_config import AwsConfigInventorySettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AwsConfigInventorySettingsConfig from a JSON string
aws_config_inventory_settings_config_instance = AwsConfigInventorySettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AwsConfigInventorySettingsConfig.to_json())

# convert the object into a dict
aws_config_inventory_settings_config_dict = aws_config_inventory_settings_config_instance.to_dict()
# create an instance of AwsConfigInventorySettingsConfig from a dict
aws_config_inventory_settings_config_from_dict = AwsConfigInventorySettingsConfig.from_dict(aws_config_inventory_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


