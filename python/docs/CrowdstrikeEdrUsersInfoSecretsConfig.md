# CrowdstrikeEdrUsersInfoSecretsConfig

CrowdStrike EDR users info secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.crowdstrike_edr_users_info_secrets_config import CrowdstrikeEdrUsersInfoSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CrowdstrikeEdrUsersInfoSecretsConfig from a JSON string
crowdstrike_edr_users_info_secrets_config_instance = CrowdstrikeEdrUsersInfoSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CrowdstrikeEdrUsersInfoSecretsConfig.to_json())

# convert the object into a dict
crowdstrike_edr_users_info_secrets_config_dict = crowdstrike_edr_users_info_secrets_config_instance.to_dict()
# create an instance of CrowdstrikeEdrUsersInfoSecretsConfig from a dict
crowdstrike_edr_users_info_secrets_config_from_dict = CrowdstrikeEdrUsersInfoSecretsConfig.from_dict(crowdstrike_edr_users_info_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


