# SyslogCertFingerprint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hash** | **string** | Hash is the client cert SHA-256 fingerprint as 64-character hex, matched case-insensitively. Required — an entry with a name but no hash is invalid. | 
**Name** | Pointer to **string** | Name is an optional human-readable label for this fingerprint, e.g. the sender or device it belongs to. | [optional] 

## Methods

### NewSyslogCertFingerprint

`func NewSyslogCertFingerprint(hash string, ) *SyslogCertFingerprint`

NewSyslogCertFingerprint instantiates a new SyslogCertFingerprint object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyslogCertFingerprintWithDefaults

`func NewSyslogCertFingerprintWithDefaults() *SyslogCertFingerprint`

NewSyslogCertFingerprintWithDefaults instantiates a new SyslogCertFingerprint object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHash

`func (o *SyslogCertFingerprint) GetHash() string`

GetHash returns the Hash field if non-nil, zero value otherwise.

### GetHashOk

`func (o *SyslogCertFingerprint) GetHashOk() (*string, bool)`

GetHashOk returns a tuple with the Hash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHash

`func (o *SyslogCertFingerprint) SetHash(v string)`

SetHash sets Hash field to given value.


### GetName

`func (o *SyslogCertFingerprint) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SyslogCertFingerprint) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SyslogCertFingerprint) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *SyslogCertFingerprint) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


