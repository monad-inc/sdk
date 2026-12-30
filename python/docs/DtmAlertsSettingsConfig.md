# DtmAlertsSettingsConfig

Google Threat Intelligence DTM Alerts settings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alert_types** | **List[str]** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. | [optional] 
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | BackfillStartTime optionally bounds the initial fetch to a past RFC 3339 timestamp. | [optional] 
**include_documents** | **bool** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. | [optional] 
**mscore_gte** | **int** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**severities** | **List[str]** | Severities optionally restricts collection to specific severities. Empty collects every severity. | [optional] 
**statuses** | **List[str]** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. | [optional] 
**truncate** | **int** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. | [optional] 
**use_synthetic_data** | **bool** | UseSyntheticData generates demo data instead of hitting the real GTI API. | [optional] 

## Example

```python
from monad.models.dtm_alerts_settings_config import DtmAlertsSettingsConfig

# TODO update the JSON string below
json = "{}"
# create an instance of DtmAlertsSettingsConfig from a JSON string
dtm_alerts_settings_config_instance = DtmAlertsSettingsConfig.from_json(json)
# print the JSON string representation of the object
print(DtmAlertsSettingsConfig.to_json())

# convert the object into a dict
dtm_alerts_settings_config_dict = dtm_alerts_settings_config_instance.to_dict()
# create an instance of DtmAlertsSettingsConfig from a dict
dtm_alerts_settings_config_from_dict = DtmAlertsSettingsConfig.from_dict(dtm_alerts_settings_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


