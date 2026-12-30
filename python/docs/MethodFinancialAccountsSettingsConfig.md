# MethodFinancialAccountsSettingsConfig

Method Financial Accounts settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_type** | **str** | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. | [optional] 
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cron** | **str** | Cron expression controlling how often the snapshot runs. Drives the pipeline schedule and enables cross-run dedup for this cron input. | 
**environment** | **str** | Method environment to connect to: production, sandbox, or development. | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData emits generated sample records instead of calling the API. | [optional] 

## Example

```python
from monad.models.method_financial_accounts_settings_config import MethodFinancialAccountsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of MethodFinancialAccountsSettingsConfig from a JSON string
method_financial_accounts_settings_config_instance = MethodFinancialAccountsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(MethodFinancialAccountsSettingsConfig.to_json())

# convert the object into a dict
method_financial_accounts_settings_config_dict = method_financial_accounts_settings_config_instance.to_dict()
# create an instance of MethodFinancialAccountsSettingsConfig from a dict
method_financial_accounts_settings_config_from_dict = MethodFinancialAccountsSettingsConfig.from_dict(method_financial_accounts_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


