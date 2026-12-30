# UpwindSecurityThreatDetectionsSettingsConfig

Upwind Security Threat Detections settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | The date to start fetching threat detections from (RFC3339). If not specified, no past records will be fetched. | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**enrich_details** | **bool** | Fetch each detection&#39;s detail record and add it under detail_record. | [optional] 
**organization_id** | **str** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. | 
**region** | [**UpwindRegion**](UpwindRegion.md) |  | 
**severity** | **str** | Optional filter: only collect detections of this severity. The API accepts one severity per request. | [optional] 
**status_filter** | **List[str]** | Optional filter: restrict returned detections to the specified statuses. | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.upwind_security_threat_detections_settings_config import UpwindSecurityThreatDetectionsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of UpwindSecurityThreatDetectionsSettingsConfig from a JSON string
upwind_security_threat_detections_settings_config_instance = UpwindSecurityThreatDetectionsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(UpwindSecurityThreatDetectionsSettingsConfig.to_json())

# convert the object into a dict
upwind_security_threat_detections_settings_config_dict = upwind_security_threat_detections_settings_config_instance.to_dict()
# create an instance of UpwindSecurityThreatDetectionsSettingsConfig from a dict
upwind_security_threat_detections_settings_config_from_dict = UpwindSecurityThreatDetectionsSettingsConfig.from_dict(upwind_security_threat_detections_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


