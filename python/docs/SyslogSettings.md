# SyslogSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cert_fingerprints** | [**List[SyslogCertFingerprint]**](SyslogCertFingerprint.md) | CertFingerprints is an optional list of client cert SHA-256 fingerprints used to identify which pipeline an incoming syslog connection belongs to. | [optional] 

## Example

```python
from monad.models.syslog_settings import SyslogSettings

# TODO update the JSON string below
json = "{}"
# create an instance of SyslogSettings from a JSON string
syslog_settings_instance = SyslogSettings.from_json(json)
# print the JSON string representation of the object
print(SyslogSettings.to_json())

# convert the object into a dict
syslog_settings_dict = syslog_settings_instance.to_dict()
# create an instance of SyslogSettings from a dict
syslog_settings_from_dict = SyslogSettings.from_dict(syslog_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


