# AzureVirtualMachineSettingsSecret

Microsoft Azure Virtual Machine secrets

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 

## Example

```python
from monad.models.azure_virtual_machine_settings_secret import AzureVirtualMachineSettingsSecret

# TODO update the JSON string below
json = "{}"
# create an instance of AzureVirtualMachineSettingsSecret from a JSON string
azure_virtual_machine_settings_secret_instance = AzureVirtualMachineSettingsSecret.from_json(json)
# print the JSON string representation of the object
print(AzureVirtualMachineSettingsSecret.to_json())

# convert the object into a dict
azure_virtual_machine_settings_secret_dict = azure_virtual_machine_settings_secret_instance.to_dict()
# create an instance of AzureVirtualMachineSettingsSecret from a dict
azure_virtual_machine_settings_secret_from_dict = AzureVirtualMachineSettingsSecret.from_dict(azure_virtual_machine_settings_secret_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


