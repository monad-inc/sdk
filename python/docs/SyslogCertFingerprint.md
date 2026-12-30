# SyslogCertFingerprint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hash** | **str** | Hash is the client cert SHA-256 fingerprint as 64-character hex, matched case-insensitively. Required — an entry with a name but no hash is invalid. | 
**name** | **str** | Name is an optional human-readable label for this fingerprint, e.g. the sender or device it belongs to. | [optional] 

## Example

```python
from monad.models.syslog_cert_fingerprint import SyslogCertFingerprint

# TODO update the JSON string below
json = "{}"
# create an instance of SyslogCertFingerprint from a JSON string
syslog_cert_fingerprint_instance = SyslogCertFingerprint.from_json(json)
# print the JSON string representation of the object
print(SyslogCertFingerprint.to_json())

# convert the object into a dict
syslog_cert_fingerprint_dict = syslog_cert_fingerprint_instance.to_dict()
# create an instance of SyslogCertFingerprint from a dict
syslog_cert_fingerprint_from_dict = SyslogCertFingerprint.from_dict(syslog_cert_fingerprint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


