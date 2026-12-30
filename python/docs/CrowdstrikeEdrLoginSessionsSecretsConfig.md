# CrowdstrikeEdrLoginSessionsSecretsConfig

CrowdStrike EDR login sessions secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.crowdstrike_edr_login_sessions_secrets_config import CrowdstrikeEdrLoginSessionsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of CrowdstrikeEdrLoginSessionsSecretsConfig from a JSON string
crowdstrike_edr_login_sessions_secrets_config_instance = CrowdstrikeEdrLoginSessionsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(CrowdstrikeEdrLoginSessionsSecretsConfig.to_json())

# convert the object into a dict
crowdstrike_edr_login_sessions_secrets_config_dict = crowdstrike_edr_login_sessions_secrets_config_instance.to_dict()
# create an instance of CrowdstrikeEdrLoginSessionsSecretsConfig from a dict
crowdstrike_edr_login_sessions_secrets_config_from_dict = CrowdstrikeEdrLoginSessionsSecretsConfig.from_dict(crowdstrike_edr_login_sessions_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


