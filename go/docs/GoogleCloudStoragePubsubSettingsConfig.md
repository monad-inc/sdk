# GoogleCloudStoragePubsubSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Compression** | **string** | Compression of the referenced objects. | 
**CredentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Format** | **string** | File format of the referenced objects. | 
**KeyFilter** | Pointer to [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**ProjectId** | **string** | The GCP project ID that contains the Pub/Sub subscription. | 
**RecordLocation** | Pointer to **string** | Record location within each parsed object. JSON only; empty &#x3D; whole record. | [optional] 
**Subscription** | **string** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. | 
**WithMetadata** | Pointer to **bool** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. | [optional] 

## Methods

### NewGoogleCloudStoragePubsubSettingsConfig

`func NewGoogleCloudStoragePubsubSettingsConfig(compression string, credentialsJson ModelsSecret, format string, projectId string, subscription string, ) *GoogleCloudStoragePubsubSettingsConfig`

NewGoogleCloudStoragePubsubSettingsConfig instantiates a new GoogleCloudStoragePubsubSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGoogleCloudStoragePubsubSettingsConfigWithDefaults

`func NewGoogleCloudStoragePubsubSettingsConfigWithDefaults() *GoogleCloudStoragePubsubSettingsConfig`

NewGoogleCloudStoragePubsubSettingsConfigWithDefaults instantiates a new GoogleCloudStoragePubsubSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompression

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetCompression() string`

GetCompression returns the Compression field if non-nil, zero value otherwise.

### GetCompressionOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetCompressionOk() (*string, bool)`

GetCompressionOk returns a tuple with the Compression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompression

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetCompression(v string)`

SetCompression sets Compression field to given value.


### GetCredentialsJson

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetCredentialsJson() ModelsSecret`

GetCredentialsJson returns the CredentialsJson field if non-nil, zero value otherwise.

### GetCredentialsJsonOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetCredentialsJsonOk() (*ModelsSecret, bool)`

GetCredentialsJsonOk returns a tuple with the CredentialsJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentialsJson

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetCredentialsJson(v ModelsSecret)`

SetCredentialsJson sets CredentialsJson field to given value.


### GetFormat

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetFormat(v string)`

SetFormat sets Format field to given value.


### GetKeyFilter

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetKeyFilter() KeyFilterKeyFilter`

GetKeyFilter returns the KeyFilter field if non-nil, zero value otherwise.

### GetKeyFilterOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetKeyFilterOk() (*KeyFilterKeyFilter, bool)`

GetKeyFilterOk returns a tuple with the KeyFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyFilter

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetKeyFilter(v KeyFilterKeyFilter)`

SetKeyFilter sets KeyFilter field to given value.

### HasKeyFilter

`func (o *GoogleCloudStoragePubsubSettingsConfig) HasKeyFilter() bool`

HasKeyFilter returns a boolean if a field has been set.

### GetProjectId

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetRecordLocation

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetRecordLocation() string`

GetRecordLocation returns the RecordLocation field if non-nil, zero value otherwise.

### GetRecordLocationOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetRecordLocationOk() (*string, bool)`

GetRecordLocationOk returns a tuple with the RecordLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordLocation

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetRecordLocation(v string)`

SetRecordLocation sets RecordLocation field to given value.

### HasRecordLocation

`func (o *GoogleCloudStoragePubsubSettingsConfig) HasRecordLocation() bool`

HasRecordLocation returns a boolean if a field has been set.

### GetSubscription

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetSubscription() string`

GetSubscription returns the Subscription field if non-nil, zero value otherwise.

### GetSubscriptionOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetSubscriptionOk() (*string, bool)`

GetSubscriptionOk returns a tuple with the Subscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscription

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetSubscription(v string)`

SetSubscription sets Subscription field to given value.


### GetWithMetadata

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetWithMetadata() bool`

GetWithMetadata returns the WithMetadata field if non-nil, zero value otherwise.

### GetWithMetadataOk

`func (o *GoogleCloudStoragePubsubSettingsConfig) GetWithMetadataOk() (*bool, bool)`

GetWithMetadataOk returns a tuple with the WithMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithMetadata

`func (o *GoogleCloudStoragePubsubSettingsConfig) SetWithMetadata(v bool)`

SetWithMetadata sets WithMetadata field to given value.

### HasWithMetadata

`func (o *GoogleCloudStoragePubsubSettingsConfig) HasWithMetadata() bool`

HasWithMetadata returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


