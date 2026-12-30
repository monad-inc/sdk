# AbnormalSettingsConfig

Abnormal Security input settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from (ISO 8601). If not specified, no past records will be fetched. | [optional] 
**base_url** | **str** | API base URL for the Abnormal Security tenant (e.g. https://api.abnormalplatform.com). The exact host depends on the tenant&#39;s region — find it in the Abnormal portal under Settings → Integrations → REST API. Do not include the /v1 version prefix. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.abnormal_settings_config import AbnormalSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AbnormalSettingsConfig from a JSON string
abnormal_settings_config_instance = AbnormalSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AbnormalSettingsConfig.to_json())

# convert the object into a dict
abnormal_settings_config_dict = abnormal_settings_config_instance.to_dict()
# create an instance of AbnormalSettingsConfig from a dict
abnormal_settings_config_from_dict = AbnormalSettingsConfig.from_dict(abnormal_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


