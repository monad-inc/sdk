# ConfluentMessagesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**ConfluentMessagesAuthConfig**](ConfluentMessagesAuthConfig.md) |  | [optional] 
**BootstrapServers** | **[]string** |  | 
**ConsumerGroup** | **string** |  | 
**Format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**StartOffset** | Pointer to [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**Topic** | **string** |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewConfluentMessagesSettingsConfig

`func NewConfluentMessagesSettingsConfig(bootstrapServers []string, consumerGroup string, format KafkabaseMessageFormat, topic string, ) *ConfluentMessagesSettingsConfig`

NewConfluentMessagesSettingsConfig instantiates a new ConfluentMessagesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConfluentMessagesSettingsConfigWithDefaults

`func NewConfluentMessagesSettingsConfigWithDefaults() *ConfluentMessagesSettingsConfig`

NewConfluentMessagesSettingsConfigWithDefaults instantiates a new ConfluentMessagesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *ConfluentMessagesSettingsConfig) GetAuthConfig() ConfluentMessagesAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *ConfluentMessagesSettingsConfig) GetAuthConfigOk() (*ConfluentMessagesAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *ConfluentMessagesSettingsConfig) SetAuthConfig(v ConfluentMessagesAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *ConfluentMessagesSettingsConfig) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetBootstrapServers

`func (o *ConfluentMessagesSettingsConfig) GetBootstrapServers() []string`

GetBootstrapServers returns the BootstrapServers field if non-nil, zero value otherwise.

### GetBootstrapServersOk

`func (o *ConfluentMessagesSettingsConfig) GetBootstrapServersOk() (*[]string, bool)`

GetBootstrapServersOk returns a tuple with the BootstrapServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapServers

`func (o *ConfluentMessagesSettingsConfig) SetBootstrapServers(v []string)`

SetBootstrapServers sets BootstrapServers field to given value.


### GetConsumerGroup

`func (o *ConfluentMessagesSettingsConfig) GetConsumerGroup() string`

GetConsumerGroup returns the ConsumerGroup field if non-nil, zero value otherwise.

### GetConsumerGroupOk

`func (o *ConfluentMessagesSettingsConfig) GetConsumerGroupOk() (*string, bool)`

GetConsumerGroupOk returns a tuple with the ConsumerGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsumerGroup

`func (o *ConfluentMessagesSettingsConfig) SetConsumerGroup(v string)`

SetConsumerGroup sets ConsumerGroup field to given value.


### GetFormat

`func (o *ConfluentMessagesSettingsConfig) GetFormat() KafkabaseMessageFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *ConfluentMessagesSettingsConfig) GetFormatOk() (*KafkabaseMessageFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *ConfluentMessagesSettingsConfig) SetFormat(v KafkabaseMessageFormat)`

SetFormat sets Format field to given value.


### GetStartOffset

`func (o *ConfluentMessagesSettingsConfig) GetStartOffset() KafkabaseStartOffset`

GetStartOffset returns the StartOffset field if non-nil, zero value otherwise.

### GetStartOffsetOk

`func (o *ConfluentMessagesSettingsConfig) GetStartOffsetOk() (*KafkabaseStartOffset, bool)`

GetStartOffsetOk returns a tuple with the StartOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartOffset

`func (o *ConfluentMessagesSettingsConfig) SetStartOffset(v KafkabaseStartOffset)`

SetStartOffset sets StartOffset field to given value.

### HasStartOffset

`func (o *ConfluentMessagesSettingsConfig) HasStartOffset() bool`

HasStartOffset returns a boolean if a field has been set.

### GetTopic

`func (o *ConfluentMessagesSettingsConfig) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *ConfluentMessagesSettingsConfig) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *ConfluentMessagesSettingsConfig) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetUseSyntheticData

`func (o *ConfluentMessagesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ConfluentMessagesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ConfluentMessagesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ConfluentMessagesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


