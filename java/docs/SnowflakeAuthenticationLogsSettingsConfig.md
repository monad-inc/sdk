

# SnowflakeAuthenticationLogsSettingsConfig

Snowflake Authentication Logs Input Settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**account** | **String** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. |  |
|**authType** | [**AuthTypeEnum**](#AuthTypeEnum) | Authentication type: \&quot;password\&quot; or \&quot;private key\&quot; |  |
|**cron** | **String** | Cron string for scheduling the ingest of your input |  |
|**role** | **String** | The name of the Role your service account was granted which can access the target data. |  |
|**source** | **SnowflakeAuthenticationLogsSource** |  |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**user** | **String** | The username of the Snowflake account used to establish the connection. |  |
|**warehouse** | **String** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. |  |



## Enum: AuthTypeEnum

| Name | Value |
|---- | -----|
| PASSWORD | &quot;password&quot; |
| PRIVATE_KEY | &quot;private key&quot; |



