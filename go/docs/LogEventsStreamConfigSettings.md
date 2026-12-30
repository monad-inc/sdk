# LogEventsStreamConfigSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Audience** | Pointer to **string** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ | [optional] 
**AuthType** | Pointer to [**Auth0AuthType**](Auth0AuthType.md) |  | [optional] 
**BaseUrl** | Pointer to **string** | Base URL for the Auth0 management console | [optional] 
**InputMode** | [**LogEventsStreamInputMode**](LogEventsStreamInputMode.md) |  | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 

## Methods

### NewLogEventsStreamConfigSettings

`func NewLogEventsStreamConfigSettings(inputMode LogEventsStreamInputMode, ) *LogEventsStreamConfigSettings`

NewLogEventsStreamConfigSettings instantiates a new LogEventsStreamConfigSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogEventsStreamConfigSettingsWithDefaults

`func NewLogEventsStreamConfigSettingsWithDefaults() *LogEventsStreamConfigSettings`

NewLogEventsStreamConfigSettingsWithDefaults instantiates a new LogEventsStreamConfigSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAudience

`func (o *LogEventsStreamConfigSettings) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *LogEventsStreamConfigSettings) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *LogEventsStreamConfigSettings) SetAudience(v string)`

SetAudience sets Audience field to given value.

### HasAudience

`func (o *LogEventsStreamConfigSettings) HasAudience() bool`

HasAudience returns a boolean if a field has been set.

### GetAuthType

`func (o *LogEventsStreamConfigSettings) GetAuthType() Auth0AuthType`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *LogEventsStreamConfigSettings) GetAuthTypeOk() (*Auth0AuthType, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *LogEventsStreamConfigSettings) SetAuthType(v Auth0AuthType)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *LogEventsStreamConfigSettings) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetBaseUrl

`func (o *LogEventsStreamConfigSettings) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *LogEventsStreamConfigSettings) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *LogEventsStreamConfigSettings) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.

### HasBaseUrl

`func (o *LogEventsStreamConfigSettings) HasBaseUrl() bool`

HasBaseUrl returns a boolean if a field has been set.

### GetInputMode

`func (o *LogEventsStreamConfigSettings) GetInputMode() LogEventsStreamInputMode`

GetInputMode returns the InputMode field if non-nil, zero value otherwise.

### GetInputModeOk

`func (o *LogEventsStreamConfigSettings) GetInputModeOk() (*LogEventsStreamInputMode, bool)`

GetInputModeOk returns a tuple with the InputMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputMode

`func (o *LogEventsStreamConfigSettings) SetInputMode(v LogEventsStreamInputMode)`

SetInputMode sets InputMode field to given value.


### GetUseSyntheticData

`func (o *LogEventsStreamConfigSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *LogEventsStreamConfigSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *LogEventsStreamConfigSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *LogEventsStreamConfigSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


