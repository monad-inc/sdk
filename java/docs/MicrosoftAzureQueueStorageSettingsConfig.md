

# MicrosoftAzureQueueStorageSettingsConfig

Azure Queue Storage settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountName** | **String** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). |  [optional] |
|**decodeBase64Messages** | **Boolean** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. |  [optional] |
|**queueName** | **String** | Queue name to consume from. |  [optional] |
|**tenantId** | **String** | The Azure Entra ID tenant (directory) ID. |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic data for testing, instead of connecting to a real data source. |  [optional] |
|**visibilityTimeoutSeconds** | **Integer** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. |  [optional] |



