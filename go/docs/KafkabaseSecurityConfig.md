# KafkabaseSecurityConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SaslPlaintext** | Pointer to [**KafkabaseSASLPlaintextVariant**](KafkabaseSASLPlaintextVariant.md) |  | [optional] 
**SaslSsl** | Pointer to [**KafkabaseSASLSSLVariant**](KafkabaseSASLSSLVariant.md) |  | [optional] 
**SaslSslMtls** | Pointer to [**KafkabaseSASLSSLMTLSVariant**](KafkabaseSASLSSLMTLSVariant.md) |  | [optional] 
**Ssl** | Pointer to [**KafkabaseSSLVariant**](KafkabaseSSLVariant.md) |  | [optional] 
**SslMtls** | Pointer to [**KafkabaseSSLMTLSVariant**](KafkabaseSSLMTLSVariant.md) |  | [optional] 
**Type** | [**KafkabaseSecurityProtocol**](KafkabaseSecurityProtocol.md) |  | 

## Methods

### NewKafkabaseSecurityConfig

`func NewKafkabaseSecurityConfig(type_ KafkabaseSecurityProtocol, ) *KafkabaseSecurityConfig`

NewKafkabaseSecurityConfig instantiates a new KafkabaseSecurityConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewKafkabaseSecurityConfigWithDefaults

`func NewKafkabaseSecurityConfigWithDefaults() *KafkabaseSecurityConfig`

NewKafkabaseSecurityConfigWithDefaults instantiates a new KafkabaseSecurityConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSaslPlaintext

`func (o *KafkabaseSecurityConfig) GetSaslPlaintext() KafkabaseSASLPlaintextVariant`

GetSaslPlaintext returns the SaslPlaintext field if non-nil, zero value otherwise.

### GetSaslPlaintextOk

`func (o *KafkabaseSecurityConfig) GetSaslPlaintextOk() (*KafkabaseSASLPlaintextVariant, bool)`

GetSaslPlaintextOk returns a tuple with the SaslPlaintext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslPlaintext

`func (o *KafkabaseSecurityConfig) SetSaslPlaintext(v KafkabaseSASLPlaintextVariant)`

SetSaslPlaintext sets SaslPlaintext field to given value.

### HasSaslPlaintext

`func (o *KafkabaseSecurityConfig) HasSaslPlaintext() bool`

HasSaslPlaintext returns a boolean if a field has been set.

### GetSaslSsl

`func (o *KafkabaseSecurityConfig) GetSaslSsl() KafkabaseSASLSSLVariant`

GetSaslSsl returns the SaslSsl field if non-nil, zero value otherwise.

### GetSaslSslOk

`func (o *KafkabaseSecurityConfig) GetSaslSslOk() (*KafkabaseSASLSSLVariant, bool)`

GetSaslSslOk returns a tuple with the SaslSsl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslSsl

`func (o *KafkabaseSecurityConfig) SetSaslSsl(v KafkabaseSASLSSLVariant)`

SetSaslSsl sets SaslSsl field to given value.

### HasSaslSsl

`func (o *KafkabaseSecurityConfig) HasSaslSsl() bool`

HasSaslSsl returns a boolean if a field has been set.

### GetSaslSslMtls

`func (o *KafkabaseSecurityConfig) GetSaslSslMtls() KafkabaseSASLSSLMTLSVariant`

GetSaslSslMtls returns the SaslSslMtls field if non-nil, zero value otherwise.

### GetSaslSslMtlsOk

`func (o *KafkabaseSecurityConfig) GetSaslSslMtlsOk() (*KafkabaseSASLSSLMTLSVariant, bool)`

GetSaslSslMtlsOk returns a tuple with the SaslSslMtls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslSslMtls

`func (o *KafkabaseSecurityConfig) SetSaslSslMtls(v KafkabaseSASLSSLMTLSVariant)`

SetSaslSslMtls sets SaslSslMtls field to given value.

### HasSaslSslMtls

`func (o *KafkabaseSecurityConfig) HasSaslSslMtls() bool`

HasSaslSslMtls returns a boolean if a field has been set.

### GetSsl

`func (o *KafkabaseSecurityConfig) GetSsl() KafkabaseSSLVariant`

GetSsl returns the Ssl field if non-nil, zero value otherwise.

### GetSslOk

`func (o *KafkabaseSecurityConfig) GetSslOk() (*KafkabaseSSLVariant, bool)`

GetSslOk returns a tuple with the Ssl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSsl

`func (o *KafkabaseSecurityConfig) SetSsl(v KafkabaseSSLVariant)`

SetSsl sets Ssl field to given value.

### HasSsl

`func (o *KafkabaseSecurityConfig) HasSsl() bool`

HasSsl returns a boolean if a field has been set.

### GetSslMtls

`func (o *KafkabaseSecurityConfig) GetSslMtls() KafkabaseSSLMTLSVariant`

GetSslMtls returns the SslMtls field if non-nil, zero value otherwise.

### GetSslMtlsOk

`func (o *KafkabaseSecurityConfig) GetSslMtlsOk() (*KafkabaseSSLMTLSVariant, bool)`

GetSslMtlsOk returns a tuple with the SslMtls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslMtls

`func (o *KafkabaseSecurityConfig) SetSslMtls(v KafkabaseSSLMTLSVariant)`

SetSslMtls sets SslMtls field to given value.

### HasSslMtls

`func (o *KafkabaseSecurityConfig) HasSslMtls() bool`

HasSslMtls returns a boolean if a field has been set.

### GetType

`func (o *KafkabaseSecurityConfig) GetType() KafkabaseSecurityProtocol`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *KafkabaseSecurityConfig) GetTypeOk() (*KafkabaseSecurityProtocol, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *KafkabaseSecurityConfig) SetType(v KafkabaseSecurityProtocol)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


