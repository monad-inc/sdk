# KafkaMessagesSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BootstrapServers** | **[]string** |  | 
**ConsumerGroup** | **string** |  | 
**Format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**SecurityConfig** | Pointer to [**KafkabaseSecurityConfig**](KafkabaseSecurityConfig.md) |  | [optional] 
**StartOffset** | Pointer to [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**Topic** | **string** |  | 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewKafkaMessagesSettingsConfig

`func NewKafkaMessagesSettingsConfig(bootstrapServers []string, consumerGroup string, format KafkabaseMessageFormat, topic string, ) *KafkaMessagesSettingsConfig`

NewKafkaMessagesSettingsConfig instantiates a new KafkaMessagesSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKafkaMessagesSettingsConfigWithDefaults

`func NewKafkaMessagesSettingsConfigWithDefaults() *KafkaMessagesSettingsConfig`

NewKafkaMessagesSettingsConfigWithDefaults instantiates a new KafkaMessagesSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBootstrapServers

`func (o *KafkaMessagesSettingsConfig) GetBootstrapServers() []string`

GetBootstrapServers returns the BootstrapServers field if non-nil, zero value otherwise.

### GetBootstrapServersOk

`func (o *KafkaMessagesSettingsConfig) GetBootstrapServersOk() (*[]string, bool)`

GetBootstrapServersOk returns a tuple with the BootstrapServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapServers

`func (o *KafkaMessagesSettingsConfig) SetBootstrapServers(v []string)`

SetBootstrapServers sets BootstrapServers field to given value.


### GetConsumerGroup

`func (o *KafkaMessagesSettingsConfig) GetConsumerGroup() string`

GetConsumerGroup returns the ConsumerGroup field if non-nil, zero value otherwise.

### GetConsumerGroupOk

`func (o *KafkaMessagesSettingsConfig) GetConsumerGroupOk() (*string, bool)`

GetConsumerGroupOk returns a tuple with the ConsumerGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsumerGroup

`func (o *KafkaMessagesSettingsConfig) SetConsumerGroup(v string)`

SetConsumerGroup sets ConsumerGroup field to given value.


### GetFormat

`func (o *KafkaMessagesSettingsConfig) GetFormat() KafkabaseMessageFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *KafkaMessagesSettingsConfig) GetFormatOk() (*KafkabaseMessageFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *KafkaMessagesSettingsConfig) SetFormat(v KafkabaseMessageFormat)`

SetFormat sets Format field to given value.


### GetSecurityConfig

`func (o *KafkaMessagesSettingsConfig) GetSecurityConfig() KafkabaseSecurityConfig`

GetSecurityConfig returns the SecurityConfig field if non-nil, zero value otherwise.

### GetSecurityConfigOk

`func (o *KafkaMessagesSettingsConfig) GetSecurityConfigOk() (*KafkabaseSecurityConfig, bool)`

GetSecurityConfigOk returns a tuple with the SecurityConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityConfig

`func (o *KafkaMessagesSettingsConfig) SetSecurityConfig(v KafkabaseSecurityConfig)`

SetSecurityConfig sets SecurityConfig field to given value.

### HasSecurityConfig

`func (o *KafkaMessagesSettingsConfig) HasSecurityConfig() bool`

HasSecurityConfig returns a boolean if a field has been set.

### GetStartOffset

`func (o *KafkaMessagesSettingsConfig) GetStartOffset() KafkabaseStartOffset`

GetStartOffset returns the StartOffset field if non-nil, zero value otherwise.

### GetStartOffsetOk

`func (o *KafkaMessagesSettingsConfig) GetStartOffsetOk() (*KafkabaseStartOffset, bool)`

GetStartOffsetOk returns a tuple with the StartOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartOffset

`func (o *KafkaMessagesSettingsConfig) SetStartOffset(v KafkabaseStartOffset)`

SetStartOffset sets StartOffset field to given value.

### HasStartOffset

`func (o *KafkaMessagesSettingsConfig) HasStartOffset() bool`

HasStartOffset returns a boolean if a field has been set.

### GetTopic

`func (o *KafkaMessagesSettingsConfig) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *KafkaMessagesSettingsConfig) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *KafkaMessagesSettingsConfig) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetUseSyntheticData

`func (o *KafkaMessagesSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *KafkaMessagesSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *KafkaMessagesSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *KafkaMessagesSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


