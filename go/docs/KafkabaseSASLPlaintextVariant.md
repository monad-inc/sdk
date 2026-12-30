# KafkabaseSASLPlaintextVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**SaslMechanism** | [**KafkabaseSASLMechanism**](KafkabaseSASLMechanism.md) |  | 
**Username** | **string** |  | 

## Methods

### NewKafkabaseSASLPlaintextVariant

`func NewKafkabaseSASLPlaintextVariant(password ModelsSecret, saslMechanism KafkabaseSASLMechanism, username string, ) *KafkabaseSASLPlaintextVariant`

NewKafkabaseSASLPlaintextVariant instantiates a new KafkabaseSASLPlaintextVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKafkabaseSASLPlaintextVariantWithDefaults

`func NewKafkabaseSASLPlaintextVariantWithDefaults() *KafkabaseSASLPlaintextVariant`

NewKafkabaseSASLPlaintextVariantWithDefaults instantiates a new KafkabaseSASLPlaintextVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPassword

`func (o *KafkabaseSASLPlaintextVariant) GetPassword() ModelsSecret`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *KafkabaseSASLPlaintextVariant) GetPasswordOk() (*ModelsSecret, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *KafkabaseSASLPlaintextVariant) SetPassword(v ModelsSecret)`

SetPassword sets Password field to given value.


### GetSaslMechanism

`func (o *KafkabaseSASLPlaintextVariant) GetSaslMechanism() KafkabaseSASLMechanism`

GetSaslMechanism returns the SaslMechanism field if non-nil, zero value otherwise.

### GetSaslMechanismOk

`func (o *KafkabaseSASLPlaintextVariant) GetSaslMechanismOk() (*KafkabaseSASLMechanism, bool)`

GetSaslMechanismOk returns a tuple with the SaslMechanism field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslMechanism

`func (o *KafkabaseSASLPlaintextVariant) SetSaslMechanism(v KafkabaseSASLMechanism)`

SetSaslMechanism sets SaslMechanism field to given value.


### GetUsername

`func (o *KafkabaseSASLPlaintextVariant) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *KafkabaseSASLPlaintextVariant) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *KafkabaseSASLPlaintextVariant) SetUsername(v string)`

SetUsername sets Username field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


