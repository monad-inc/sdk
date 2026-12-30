

# ProofpointSettingsConfig

Proofpoint Adaptive Email DLP settings shared by every Proofpoint input

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiToken** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching from on the first run (RFC 3339); empty starts from the first run. |  [optional] |
|**region** | [**RegionEnum**](#RegionEnum) | Region the tenant is hosted in; selects the API host (EU: tessian-platform.com, US: tessian-app.com). |  |
|**subdomain** | **String** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of calling the API. |  [optional] |



## Enum: RegionEnum

| Name | Value |
|---- | -----|
| EU | &quot;eu&quot; |
| US | &quot;us&quot; |



