# ProofpointSettingsConfig

Proofpoint Adaptive Email DLP settings shared by every Proofpoint input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching from on the first run (RFC 3339); empty starts from the first run. | [optional] 
**region** | **str** | Region the tenant is hosted in; selects the API host (EU: tessian-platform.com, US: tessian-app.com). | 
**subdomain** | **str** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of calling the API. | [optional] 

## Example

```python
from monad.models.proofpoint_settings_config import ProofpointSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ProofpointSettingsConfig from a JSON string
proofpoint_settings_config_instance = ProofpointSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(ProofpointSettingsConfig.to_json())

# convert the object into a dict
proofpoint_settings_config_dict = proofpoint_settings_config_instance.to_dict()
# create an instance of ProofpointSettingsConfig from a dict
proofpoint_settings_config_from_dict = ProofpointSettingsConfig.from_dict(proofpoint_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


