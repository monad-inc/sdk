# MethodFinancialWebhooksSettingsConfig

Method Financial Webhooks settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** | Cron expression controlling how often the snapshot runs. | 
**environment** | **str** | Method environment to connect to: production, sandbox, or development; empty means production. | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Example

```python
from monad.models.method_financial_webhooks_settings_config import MethodFinancialWebhooksSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MethodFinancialWebhooksSettingsConfig from a JSON string
method_financial_webhooks_settings_config_instance = MethodFinancialWebhooksSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MethodFinancialWebhooksSettingsConfig.to_json())

# convert the object into a dict
method_financial_webhooks_settings_config_dict = method_financial_webhooks_settings_config_instance.to_dict()
# create an instance of MethodFinancialWebhooksSettingsConfig from a dict
method_financial_webhooks_settings_config_from_dict = MethodFinancialWebhooksSettingsConfig.from_dict(method_financial_webhooks_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


