# ConfluentAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthConfig** | Pointer to [**ConfluentAuditLogsAuthConfig**](ConfluentAuditLogsAuthConfig.md) |  | [optional] 
**BootstrapServers** | **[]string** |  | 
**ConsumerGroup** | **string** |  | 
**Format** | [**KafkabaseMessageFormat**](KafkabaseMessageFormat.md) |  | 
**StartOffset** | Pointer to [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**UseSyntheticData** | Pointer to **bool** |  | [optional] 

## Methods

### NewConfluentAuditLogsSettingsConfig

`func NewConfluentAuditLogsSettingsConfig(bootstrapServers []string, consumerGroup string, format KafkabaseMessageFormat, ) *ConfluentAuditLogsSettingsConfig`

NewConfluentAuditLogsSettingsConfig instantiates a new ConfluentAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConfluentAuditLogsSettingsConfigWithDefaults

`func NewConfluentAuditLogsSettingsConfigWithDefaults() *ConfluentAuditLogsSettingsConfig`

NewConfluentAuditLogsSettingsConfigWithDefaults instantiates a new ConfluentAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAuthConfig

`func (o *ConfluentAuditLogsSettingsConfig) GetAuthConfig() ConfluentAuditLogsAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *ConfluentAuditLogsSettingsConfig) GetAuthConfigOk() (*ConfluentAuditLogsAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *ConfluentAuditLogsSettingsConfig) SetAuthConfig(v ConfluentAuditLogsAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *ConfluentAuditLogsSettingsConfig) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetBootstrapServers

`func (o *ConfluentAuditLogsSettingsConfig) GetBootstrapServers() []string`

GetBootstrapServers returns the BootstrapServers field if non-nil, zero value otherwise.

### GetBootstrapServersOk

`func (o *ConfluentAuditLogsSettingsConfig) GetBootstrapServersOk() (*[]string, bool)`

GetBootstrapServersOk returns a tuple with the BootstrapServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapServers

`func (o *ConfluentAuditLogsSettingsConfig) SetBootstrapServers(v []string)`

SetBootstrapServers sets BootstrapServers field to given value.


### GetConsumerGroup

`func (o *ConfluentAuditLogsSettingsConfig) GetConsumerGroup() string`

GetConsumerGroup returns the ConsumerGroup field if non-nil, zero value otherwise.

### GetConsumerGroupOk

`func (o *ConfluentAuditLogsSettingsConfig) GetConsumerGroupOk() (*string, bool)`

GetConsumerGroupOk returns a tuple with the ConsumerGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsumerGroup

`func (o *ConfluentAuditLogsSettingsConfig) SetConsumerGroup(v string)`

SetConsumerGroup sets ConsumerGroup field to given value.


### GetFormat

`func (o *ConfluentAuditLogsSettingsConfig) GetFormat() KafkabaseMessageFormat`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *ConfluentAuditLogsSettingsConfig) GetFormatOk() (*KafkabaseMessageFormat, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *ConfluentAuditLogsSettingsConfig) SetFormat(v KafkabaseMessageFormat)`

SetFormat sets Format field to given value.


### GetStartOffset

`func (o *ConfluentAuditLogsSettingsConfig) GetStartOffset() KafkabaseStartOffset`

GetStartOffset returns the StartOffset field if non-nil, zero value otherwise.

### GetStartOffsetOk

`func (o *ConfluentAuditLogsSettingsConfig) GetStartOffsetOk() (*KafkabaseStartOffset, bool)`

GetStartOffsetOk returns a tuple with the StartOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartOffset

`func (o *ConfluentAuditLogsSettingsConfig) SetStartOffset(v KafkabaseStartOffset)`

SetStartOffset sets StartOffset field to given value.

### HasStartOffset

`func (o *ConfluentAuditLogsSettingsConfig) HasStartOffset() bool`

HasStartOffset returns a boolean if a field has been set.

### GetUseSyntheticData

`func (o *ConfluentAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *ConfluentAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *ConfluentAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *ConfluentAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


