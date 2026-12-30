

# JamfComputersInventorySettingsConfig

Jamf Pro Computers Inventory settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**baseUrl** | **String** | Tenant base URL for the Jamf Pro instance (e.g. https://acme.jamfcloud.com). |  |
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**cron** | **String** | Cron schedule for the inventory sync. Jamf recommends no more than one full sync per day. |  |
|**sections** | **List&lt;String&gt;** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



