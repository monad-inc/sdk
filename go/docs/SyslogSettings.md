# SyslogSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CertFingerprints** | Pointer to [**[]SyslogCertFingerprint**](SyslogCertFingerprint.md) | CertFingerprints is an optional list of client cert SHA-256 fingerprints used to identify which pipeline an incoming syslog connection belongs to. | [optional] 

## Methods

### NewSyslogSettings

`func NewSyslogSettings() *SyslogSettings`

NewSyslogSettings instantiates a new SyslogSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSyslogSettingsWithDefaults

`func NewSyslogSettingsWithDefaults() *SyslogSettings`

NewSyslogSettingsWithDefaults instantiates a new SyslogSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCertFingerprints

`func (o *SyslogSettings) GetCertFingerprints() []SyslogCertFingerprint`

GetCertFingerprints returns the CertFingerprints field if non-nil, zero value otherwise.

### GetCertFingerprintsOk

`func (o *SyslogSettings) GetCertFingerprintsOk() (*[]SyslogCertFingerprint, bool)`

GetCertFingerprintsOk returns a tuple with the CertFingerprints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertFingerprints

`func (o *SyslogSettings) SetCertFingerprints(v []SyslogCertFingerprint)`

SetCertFingerprints sets CertFingerprints field to given value.

### HasCertFingerprints

`func (o *SyslogSettings) HasCertFingerprints() bool`

HasCertFingerprints returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


