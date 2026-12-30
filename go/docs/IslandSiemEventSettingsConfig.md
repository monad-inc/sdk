# IslandSiemEventSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuditId** | **string** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. | 
**SiemKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewIslandSiemEventSettingsConfig

`func NewIslandSiemEventSettingsConfig(auditId string, siemKey ModelsSecret, ) *IslandSiemEventSettingsConfig`

NewIslandSiemEventSettingsConfig instantiates a new IslandSiemEventSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIslandSiemEventSettingsConfigWithDefaults

`func NewIslandSiemEventSettingsConfigWithDefaults() *IslandSiemEventSettingsConfig`

NewIslandSiemEventSettingsConfigWithDefaults instantiates a new IslandSiemEventSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuditId

`func (o *IslandSiemEventSettingsConfig) GetAuditId() string`

GetAuditId returns the AuditId field if non-nil, zero value otherwise.

### GetAuditIdOk

`func (o *IslandSiemEventSettingsConfig) GetAuditIdOk() (*string, bool)`

GetAuditIdOk returns a tuple with the AuditId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditId

`func (o *IslandSiemEventSettingsConfig) SetAuditId(v string)`

SetAuditId sets AuditId field to given value.


### GetSiemKey

`func (o *IslandSiemEventSettingsConfig) GetSiemKey() ModelsSecret`

GetSiemKey returns the SiemKey field if non-nil, zero value otherwise.

### GetSiemKeyOk

`func (o *IslandSiemEventSettingsConfig) GetSiemKeyOk() (*ModelsSecret, bool)`

GetSiemKeyOk returns a tuple with the SiemKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiemKey

`func (o *IslandSiemEventSettingsConfig) SetSiemKey(v ModelsSecret)`

SetSiemKey sets SiemKey field to given value.


### GetUseSyntheticData

`func (o *IslandSiemEventSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *IslandSiemEventSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *IslandSiemEventSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *IslandSiemEventSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


