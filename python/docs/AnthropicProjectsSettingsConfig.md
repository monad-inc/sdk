# AnthropicProjectsSettingsConfig

Anthropic projects settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cron** | **str** | Cron string for scheduling the ingest of your input. eg: &#x60;0 0 * * *&#x60; - Daily at midnight, or &#x60;*/15 * * * *&#x60; - Every 15 minutes. Defaults to an hour. | [optional] 
**organization_ids** | **List[str]** | List of Anthropic organization IDs to fetch projects for. If not specified, projects for all organizations accessible by the provided access key will be fetched. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic data for testing, instead of connecting to a real data source. Defaults to an hourly cron schedule for cron-based inputs. | [optional] 

## Example

```python
from monad.models.anthropic_projects_settings_config import AnthropicProjectsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of AnthropicProjectsSettingsConfig from a JSON string
anthropic_projects_settings_config_instance = AnthropicProjectsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(AnthropicProjectsSettingsConfig.to_json())

# convert the object into a dict
anthropic_projects_settings_config_dict = anthropic_projects_settings_config_instance.to_dict()
# create an instance of AnthropicProjectsSettingsConfig from a dict
anthropic_projects_settings_config_from_dict = AnthropicProjectsSettingsConfig.from_dict(anthropic_projects_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


