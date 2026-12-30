# TailscaleNetworkFlowLogsSettingsConfig

Tailscale Network Flow Logs settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from, up to a maximum lookback of 30 days (Tailscale&#39;s retention limit); older values are clamped to 30 days ago. If not specified, no past records are fetched and syncing starts from the current time. All syncs thereafter are incremental. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**tailnet_id** | **str** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.tailscale_network_flow_logs_settings_config import TailscaleNetworkFlowLogsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of TailscaleNetworkFlowLogsSettingsConfig from a JSON string
tailscale_network_flow_logs_settings_config_instance = TailscaleNetworkFlowLogsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(TailscaleNetworkFlowLogsSettingsConfig.to_json())

# convert the object into a dict
tailscale_network_flow_logs_settings_config_dict = tailscale_network_flow_logs_settings_config_instance.to_dict()
# create an instance of TailscaleNetworkFlowLogsSettingsConfig from a dict
tailscale_network_flow_logs_settings_config_from_dict = TailscaleNetworkFlowLogsSettingsConfig.from_dict(tailscale_network_flow_logs_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


