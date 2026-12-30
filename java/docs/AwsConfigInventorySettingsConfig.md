

# AwsConfigInventorySettingsConfig

AWS Config Inventory settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authConfig** | [**AwsConfigInventoryAuthConfig**](AwsConfigInventoryAuthConfig.md) |  |  [optional] |
|**cron** | **String** | Cron string for scheduling the ingest of your input. eg: &#x60;0 0 * * *&#x60; - Daily at midnight, or &#x60;*_/15 * * * *&#x60; - Every 15 minutes |  [optional] |
|**region** | **String** | The AWS region to query AWS Config in. |  |
|**resourceTypes** | **List&lt;String&gt;** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



