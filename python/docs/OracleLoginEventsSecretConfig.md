# OracleLoginEventsSecretConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.oracle_login_events_secret_config import OracleLoginEventsSecretConfig

# TODO update the JSON string below
json = "{}"
# create an instance of OracleLoginEventsSecretConfig from a JSON string
oracle_login_events_secret_config_instance = OracleLoginEventsSecretConfig.from_json(json)
# print the JSON string representation of the object
print(OracleLoginEventsSecretConfig.to_json())

# convert the object into a dict
oracle_login_events_secret_config_dict = oracle_login_events_secret_config_instance.to_dict()
# create an instance of OracleLoginEventsSecretConfig from a dict
oracle_login_events_secret_config_from_dict = OracleLoginEventsSecretConfig.from_dict(oracle_login_events_secret_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


