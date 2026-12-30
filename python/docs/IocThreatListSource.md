# IocThreatListSource

Source selects the threat list and the IOC types to collect from it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cryptominer** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**first_stage_delivery_vectors** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**infostealer** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**iot** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**linux** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**malicious_network_infrastructure** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**malware** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**mobile** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**osx** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**phishing** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**ransomware** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**threat_actor** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**threat_list_id** | **str** |  | 
**trending** | [**IocListSelection**](IocListSelection.md) |  | [optional] 
**vulnerability_weaponization** | [**IocListSelection**](IocListSelection.md) |  | [optional] 

## Example

```python
from monad.models.ioc_threat_list_source import IocThreatListSource

# TODO update the JSON string below
json = "{}"
# create an instance of IocThreatListSource from a JSON string
ioc_threat_list_source_instance = IocThreatListSource.from_json(json)
# print the JSON string representation of the object
print(IocThreatListSource.to_json())

# convert the object into a dict
ioc_threat_list_source_dict = ioc_threat_list_source_instance.to_dict()
# create an instance of IocThreatListSource from a dict
ioc_threat_list_source_from_dict = IocThreatListSource.from_dict(ioc_threat_list_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


