# Auth0ConfigSettings

Settings for Auth0 Log Events Input

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audience** | **str** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ | 
**auth_type** | [**Auth0AuthType**](Auth0AuthType.md) |  | 
**base_url** | **str** | Base URL for the Auth0 management console | 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Example

```python
from monad.models.auth0_config_settings import Auth0ConfigSettings

# TODO update the JSON string below
json = "{}"
# create an instance of Auth0ConfigSettings from a JSON string
auth0_config_settings_instance = Auth0ConfigSettings.from_json(json)
# print the JSON string representation of the object
print(Auth0ConfigSettings.to_json())

# convert the object into a dict
auth0_config_settings_dict = auth0_config_settings_instance.to_dict()
# create an instance of Auth0ConfigSettings from a dict
auth0_config_settings_from_dict = Auth0ConfigSettings.from_dict(auth0_config_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


