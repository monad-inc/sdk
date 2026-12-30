

# UpwindSecurityInventoryAssetsSettingsConfig

Upwind Security Inventory Assets settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**cloudProvider** | **String** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. |  |
|**cron** | **String** | Cron expression defining the polling interval (5-field, standard syntax). |  |
|**organizationId** | **String** | The Upwind organization ID (format: org_&lt;alphanumeric&gt;). Found in your Upwind console under organization settings. |  |
|**region** | **UpwindRegion** |  |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



