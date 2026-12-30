# TailscaleNetworkFlowLogsSecretsConfig

Tailscale Network Flow Logs secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 

## Example

```python
from monad.models.tailscale_network_flow_logs_secrets_config import TailscaleNetworkFlowLogsSecretsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TailscaleNetworkFlowLogsSecretsConfig from a JSON string
tailscale_network_flow_logs_secrets_config_instance = TailscaleNetworkFlowLogsSecretsConfig.from_json(json)
# print the JSON string representation of the object
print(TailscaleNetworkFlowLogsSecretsConfig.to_json())

# convert the object into a dict
tailscale_network_flow_logs_secrets_config_dict = tailscale_network_flow_logs_secrets_config_instance.to_dict()
# create an instance of TailscaleNetworkFlowLogsSecretsConfig from a dict
tailscale_network_flow_logs_secrets_config_from_dict = TailscaleNetworkFlowLogsSecretsConfig.from_dict(tailscale_network_flow_logs_secrets_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


