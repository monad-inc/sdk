# CrowdstrikeEdrDeviceDetailsSecretsConfig

CrowdStrike EDR device details secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.crowdstrike_edr_device_details_secrets_config import CrowdstrikeEdrDeviceDetailsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CrowdstrikeEdrDeviceDetailsSecretsConfig from a JSON string
crowdstrike_edr_device_details_secrets_config_instance = CrowdstrikeEdrDeviceDetailsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CrowdstrikeEdrDeviceDetailsSecretsConfig.to_json())

# convert the object into a dict
crowdstrike_edr_device_details_secrets_config_dict = crowdstrike_edr_device_details_secrets_config_instance.to_dict()
# create an instance of CrowdstrikeEdrDeviceDetailsSecretsConfig from a dict
crowdstrike_edr_device_details_secrets_config_from_dict = CrowdstrikeEdrDeviceDetailsSecretsConfig.from_dict(crowdstrike_edr_device_details_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


