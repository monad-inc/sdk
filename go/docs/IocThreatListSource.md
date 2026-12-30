# IocThreatListSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cryptominer** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**FirstStageDeliveryVectors** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Infostealer** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Iot** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Linux** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**MaliciousNetworkInfrastructure** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Malware** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Mobile** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Osx** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Phishing** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**Ransomware** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**ThreatActor** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**ThreatListId** | **string** |  | 
**Trending** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 
**VulnerabilityWeaponization** | Pointer to [**IocListSelection**](IocListSelection.md) |  | [optional] 

## Methods

### NewIocThreatListSource

`func NewIocThreatListSource(threatListId string, ) *IocThreatListSource`

NewIocThreatListSource instantiates a new IocThreatListSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIocThreatListSourceWithDefaults

`func NewIocThreatListSourceWithDefaults() *IocThreatListSource`

NewIocThreatListSourceWithDefaults instantiates a new IocThreatListSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCryptominer

`func (o *IocThreatListSource) GetCryptominer() IocListSelection`

GetCryptominer returns the Cryptominer field if non-nil, zero value otherwise.

### GetCryptominerOk

`func (o *IocThreatListSource) GetCryptominerOk() (*IocListSelection, bool)`

GetCryptominerOk returns a tuple with the Cryptominer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCryptominer

`func (o *IocThreatListSource) SetCryptominer(v IocListSelection)`

SetCryptominer sets Cryptominer field to given value.

### HasCryptominer

`func (o *IocThreatListSource) HasCryptominer() bool`

HasCryptominer returns a boolean if a field has been set.

### GetFirstStageDeliveryVectors

`func (o *IocThreatListSource) GetFirstStageDeliveryVectors() IocListSelection`

GetFirstStageDeliveryVectors returns the FirstStageDeliveryVectors field if non-nil, zero value otherwise.

### GetFirstStageDeliveryVectorsOk

`func (o *IocThreatListSource) GetFirstStageDeliveryVectorsOk() (*IocListSelection, bool)`

GetFirstStageDeliveryVectorsOk returns a tuple with the FirstStageDeliveryVectors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstStageDeliveryVectors

`func (o *IocThreatListSource) SetFirstStageDeliveryVectors(v IocListSelection)`

SetFirstStageDeliveryVectors sets FirstStageDeliveryVectors field to given value.

### HasFirstStageDeliveryVectors

`func (o *IocThreatListSource) HasFirstStageDeliveryVectors() bool`

HasFirstStageDeliveryVectors returns a boolean if a field has been set.

### GetInfostealer

`func (o *IocThreatListSource) GetInfostealer() IocListSelection`

GetInfostealer returns the Infostealer field if non-nil, zero value otherwise.

### GetInfostealerOk

`func (o *IocThreatListSource) GetInfostealerOk() (*IocListSelection, bool)`

GetInfostealerOk returns a tuple with the Infostealer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInfostealer

`func (o *IocThreatListSource) SetInfostealer(v IocListSelection)`

SetInfostealer sets Infostealer field to given value.

### HasInfostealer

`func (o *IocThreatListSource) HasInfostealer() bool`

HasInfostealer returns a boolean if a field has been set.

### GetIot

`func (o *IocThreatListSource) GetIot() IocListSelection`

GetIot returns the Iot field if non-nil, zero value otherwise.

### GetIotOk

`func (o *IocThreatListSource) GetIotOk() (*IocListSelection, bool)`

GetIotOk returns a tuple with the Iot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIot

`func (o *IocThreatListSource) SetIot(v IocListSelection)`

SetIot sets Iot field to given value.

### HasIot

`func (o *IocThreatListSource) HasIot() bool`

HasIot returns a boolean if a field has been set.

### GetLinux

`func (o *IocThreatListSource) GetLinux() IocListSelection`

GetLinux returns the Linux field if non-nil, zero value otherwise.

### GetLinuxOk

`func (o *IocThreatListSource) GetLinuxOk() (*IocListSelection, bool)`

GetLinuxOk returns a tuple with the Linux field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinux

`func (o *IocThreatListSource) SetLinux(v IocListSelection)`

SetLinux sets Linux field to given value.

### HasLinux

`func (o *IocThreatListSource) HasLinux() bool`

HasLinux returns a boolean if a field has been set.

### GetMaliciousNetworkInfrastructure

`func (o *IocThreatListSource) GetMaliciousNetworkInfrastructure() IocListSelection`

GetMaliciousNetworkInfrastructure returns the MaliciousNetworkInfrastructure field if non-nil, zero value otherwise.

### GetMaliciousNetworkInfrastructureOk

`func (o *IocThreatListSource) GetMaliciousNetworkInfrastructureOk() (*IocListSelection, bool)`

GetMaliciousNetworkInfrastructureOk returns a tuple with the MaliciousNetworkInfrastructure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaliciousNetworkInfrastructure

`func (o *IocThreatListSource) SetMaliciousNetworkInfrastructure(v IocListSelection)`

SetMaliciousNetworkInfrastructure sets MaliciousNetworkInfrastructure field to given value.

### HasMaliciousNetworkInfrastructure

`func (o *IocThreatListSource) HasMaliciousNetworkInfrastructure() bool`

HasMaliciousNetworkInfrastructure returns a boolean if a field has been set.

### GetMalware

`func (o *IocThreatListSource) GetMalware() IocListSelection`

GetMalware returns the Malware field if non-nil, zero value otherwise.

### GetMalwareOk

`func (o *IocThreatListSource) GetMalwareOk() (*IocListSelection, bool)`

GetMalwareOk returns a tuple with the Malware field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMalware

`func (o *IocThreatListSource) SetMalware(v IocListSelection)`

SetMalware sets Malware field to given value.

### HasMalware

`func (o *IocThreatListSource) HasMalware() bool`

HasMalware returns a boolean if a field has been set.

### GetMobile

`func (o *IocThreatListSource) GetMobile() IocListSelection`

GetMobile returns the Mobile field if non-nil, zero value otherwise.

### GetMobileOk

`func (o *IocThreatListSource) GetMobileOk() (*IocListSelection, bool)`

GetMobileOk returns a tuple with the Mobile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobile

`func (o *IocThreatListSource) SetMobile(v IocListSelection)`

SetMobile sets Mobile field to given value.

### HasMobile

`func (o *IocThreatListSource) HasMobile() bool`

HasMobile returns a boolean if a field has been set.

### GetOsx

`func (o *IocThreatListSource) GetOsx() IocListSelection`

GetOsx returns the Osx field if non-nil, zero value otherwise.

### GetOsxOk

`func (o *IocThreatListSource) GetOsxOk() (*IocListSelection, bool)`

GetOsxOk returns a tuple with the Osx field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOsx

`func (o *IocThreatListSource) SetOsx(v IocListSelection)`

SetOsx sets Osx field to given value.

### HasOsx

`func (o *IocThreatListSource) HasOsx() bool`

HasOsx returns a boolean if a field has been set.

### GetPhishing

`func (o *IocThreatListSource) GetPhishing() IocListSelection`

GetPhishing returns the Phishing field if non-nil, zero value otherwise.

### GetPhishingOk

`func (o *IocThreatListSource) GetPhishingOk() (*IocListSelection, bool)`

GetPhishingOk returns a tuple with the Phishing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhishing

`func (o *IocThreatListSource) SetPhishing(v IocListSelection)`

SetPhishing sets Phishing field to given value.

### HasPhishing

`func (o *IocThreatListSource) HasPhishing() bool`

HasPhishing returns a boolean if a field has been set.

### GetRansomware

`func (o *IocThreatListSource) GetRansomware() IocListSelection`

GetRansomware returns the Ransomware field if non-nil, zero value otherwise.

### GetRansomwareOk

`func (o *IocThreatListSource) GetRansomwareOk() (*IocListSelection, bool)`

GetRansomwareOk returns a tuple with the Ransomware field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRansomware

`func (o *IocThreatListSource) SetRansomware(v IocListSelection)`

SetRansomware sets Ransomware field to given value.

### HasRansomware

`func (o *IocThreatListSource) HasRansomware() bool`

HasRansomware returns a boolean if a field has been set.

### GetThreatActor

`func (o *IocThreatListSource) GetThreatActor() IocListSelection`

GetThreatActor returns the ThreatActor field if non-nil, zero value otherwise.

### GetThreatActorOk

`func (o *IocThreatListSource) GetThreatActorOk() (*IocListSelection, bool)`

GetThreatActorOk returns a tuple with the ThreatActor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreatActor

`func (o *IocThreatListSource) SetThreatActor(v IocListSelection)`

SetThreatActor sets ThreatActor field to given value.

### HasThreatActor

`func (o *IocThreatListSource) HasThreatActor() bool`

HasThreatActor returns a boolean if a field has been set.

### GetThreatListId

`func (o *IocThreatListSource) GetThreatListId() string`

GetThreatListId returns the ThreatListId field if non-nil, zero value otherwise.

### GetThreatListIdOk

`func (o *IocThreatListSource) GetThreatListIdOk() (*string, bool)`

GetThreatListIdOk returns a tuple with the ThreatListId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreatListId

`func (o *IocThreatListSource) SetThreatListId(v string)`

SetThreatListId sets ThreatListId field to given value.


### GetTrending

`func (o *IocThreatListSource) GetTrending() IocListSelection`

GetTrending returns the Trending field if non-nil, zero value otherwise.

### GetTrendingOk

`func (o *IocThreatListSource) GetTrendingOk() (*IocListSelection, bool)`

GetTrendingOk returns a tuple with the Trending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrending

`func (o *IocThreatListSource) SetTrending(v IocListSelection)`

SetTrending sets Trending field to given value.

### HasTrending

`func (o *IocThreatListSource) HasTrending() bool`

HasTrending returns a boolean if a field has been set.

### GetVulnerabilityWeaponization

`func (o *IocThreatListSource) GetVulnerabilityWeaponization() IocListSelection`

GetVulnerabilityWeaponization returns the VulnerabilityWeaponization field if non-nil, zero value otherwise.

### GetVulnerabilityWeaponizationOk

`func (o *IocThreatListSource) GetVulnerabilityWeaponizationOk() (*IocListSelection, bool)`

GetVulnerabilityWeaponizationOk returns a tuple with the VulnerabilityWeaponization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilityWeaponization

`func (o *IocThreatListSource) SetVulnerabilityWeaponization(v IocListSelection)`

SetVulnerabilityWeaponization sets VulnerabilityWeaponization field to given value.

### HasVulnerabilityWeaponization

`func (o *IocThreatListSource) HasVulnerabilityWeaponization() bool`

HasVulnerabilityWeaponization returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


