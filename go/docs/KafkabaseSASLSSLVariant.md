# KafkabaseSASLSSLVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CaCertificate** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**SaslMechanism** | [**KafkabaseSASLMechanism**](KafkabaseSASLMechanism.md) |  | 
**Username** | **string** |  | 

## Methods

### NewKafkabaseSASLSSLVariant

`func NewKafkabaseSASLSSLVariant(caCertificate ModelsSecret, password ModelsSecret, saslMechanism KafkabaseSASLMechanism, username string, ) *KafkabaseSASLSSLVariant`

NewKafkabaseSASLSSLVariant instantiates a new KafkabaseSASLSSLVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKafkabaseSASLSSLVariantWithDefaults

`func NewKafkabaseSASLSSLVariantWithDefaults() *KafkabaseSASLSSLVariant`

NewKafkabaseSASLSSLVariantWithDefaults instantiates a new KafkabaseSASLSSLVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCaCertificate

`func (o *KafkabaseSASLSSLVariant) GetCaCertificate() ModelsSecret`

GetCaCertificate returns the CaCertificate field if non-nil, zero value otherwise.

### GetCaCertificateOk

`func (o *KafkabaseSASLSSLVariant) GetCaCertificateOk() (*ModelsSecret, bool)`

GetCaCertificateOk returns a tuple with the CaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaCertificate

`func (o *KafkabaseSASLSSLVariant) SetCaCertificate(v ModelsSecret)`

SetCaCertificate sets CaCertificate field to given value.


### GetPassword

`func (o *KafkabaseSASLSSLVariant) GetPassword() ModelsSecret`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *KafkabaseSASLSSLVariant) GetPasswordOk() (*ModelsSecret, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *KafkabaseSASLSSLVariant) SetPassword(v ModelsSecret)`

SetPassword sets Password field to given value.


### GetSaslMechanism

`func (o *KafkabaseSASLSSLVariant) GetSaslMechanism() KafkabaseSASLMechanism`

GetSaslMechanism returns the SaslMechanism field if non-nil, zero value otherwise.

### GetSaslMechanismOk

`func (o *KafkabaseSASLSSLVariant) GetSaslMechanismOk() (*KafkabaseSASLMechanism, bool)`

GetSaslMechanismOk returns a tuple with the SaslMechanism field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslMechanism

`func (o *KafkabaseSASLSSLVariant) SetSaslMechanism(v KafkabaseSASLMechanism)`

SetSaslMechanism sets SaslMechanism field to given value.


### GetUsername

`func (o *KafkabaseSASLSSLVariant) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *KafkabaseSASLSSLVariant) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *KafkabaseSASLSSLVariant) SetUsername(v string)`

SetUsername sets Username field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


