

# DefenderXdrSettingsConfig

Microsoft Defender XDR settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, a full sync of is fetched on the first sync. All syncs thereafter will be incremental. |  [optional] |
|**interval** | **Integer** | How often to check for new alerts in seconds |  [optional] |
|**tenantId** | **String** | TenantID is the Azure Active Directory tenant ID |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



