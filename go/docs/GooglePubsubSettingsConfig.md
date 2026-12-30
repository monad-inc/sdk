# GooglePubsubSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | Pointer to **string** | The GCP project ID that contains the Pub/Sub subscription. | [optional] 
**SubscriptionId** | Pointer to **string** | The Pub/Sub subscription name to pull messages from. | [optional] 

## Methods

### NewGooglePubsubSettingsConfig

`func NewGooglePubsubSettingsConfig() *GooglePubsubSettingsConfig`

NewGooglePubsubSettingsConfig instantiates a new GooglePubsubSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGooglePubsubSettingsConfigWithDefaults

`func NewGooglePubsubSettingsConfigWithDefaults() *GooglePubsubSettingsConfig`

NewGooglePubsubSettingsConfigWithDefaults instantiates a new GooglePubsubSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *GooglePubsubSettingsConfig) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *GooglePubsubSettingsConfig) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *GooglePubsubSettingsConfig) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *GooglePubsubSettingsConfig) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetSubscriptionId

`func (o *GooglePubsubSettingsConfig) GetSubscriptionId() string`

GetSubscriptionId returns the SubscriptionId field if non-nil, zero value otherwise.

### GetSubscriptionIdOk

`func (o *GooglePubsubSettingsConfig) GetSubscriptionIdOk() (*string, bool)`

GetSubscriptionIdOk returns a tuple with the SubscriptionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionId

`func (o *GooglePubsubSettingsConfig) SetSubscriptionId(v string)`

SetSubscriptionId sets SubscriptionId field to given value.

### HasSubscriptionId

`func (o *GooglePubsubSettingsConfig) HasSubscriptionId() bool`

HasSubscriptionId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


