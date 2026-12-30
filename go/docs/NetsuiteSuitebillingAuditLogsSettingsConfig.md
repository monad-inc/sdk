# NetsuiteSuitebillingAuditLogsSettingsConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **string** | NetSuite account ID / realm (e.g. \&quot;1234567\&quot; or \&quot;1234567_SB1\&quot; for a sandbox). Used to build the per-account SuiteTalk host (https://&lt;account&gt;.suitetalk.api.netsuite.com). | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from in RFC 3339 format. If not specified, the first sync starts from now; all syncs thereafter are incremental. | [optional] 
**CertificateId** | **string** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. | 
**RecordTypeIds** | **[]string** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to NetSuite. | [optional] 

## Methods

### NewNetsuiteSuitebillingAuditLogsSettingsConfig

`func NewNetsuiteSuitebillingAuditLogsSettingsConfig(accountId string, certificateId string, recordTypeIds []string, ) *NetsuiteSuitebillingAuditLogsSettingsConfig`

NewNetsuiteSuitebillingAuditLogsSettingsConfig instantiates a new NetsuiteSuitebillingAuditLogsSettingsConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetsuiteSuitebillingAuditLogsSettingsConfigWithDefaults

`func NewNetsuiteSuitebillingAuditLogsSettingsConfigWithDefaults() *NetsuiteSuitebillingAuditLogsSettingsConfig`

NewNetsuiteSuitebillingAuditLogsSettingsConfigWithDefaults instantiates a new NetsuiteSuitebillingAuditLogsSettingsConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### GetBackfillStartTime

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetCertificateId

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetCertificateId() string`

GetCertificateId returns the CertificateId field if non-nil, zero value otherwise.

### GetCertificateIdOk

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetCertificateIdOk() (*string, bool)`

GetCertificateIdOk returns a tuple with the CertificateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificateId

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) SetCertificateId(v string)`

SetCertificateId sets CertificateId field to given value.


### GetRecordTypeIds

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetRecordTypeIds() []string`

GetRecordTypeIds returns the RecordTypeIds field if non-nil, zero value otherwise.

### GetRecordTypeIdsOk

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetRecordTypeIdsOk() (*[]string, bool)`

GetRecordTypeIdsOk returns a tuple with the RecordTypeIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordTypeIds

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) SetRecordTypeIds(v []string)`

SetRecordTypeIds sets RecordTypeIds field to given value.


### GetUseSyntheticData

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *NetsuiteSuitebillingAuditLogsSettingsConfig) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


