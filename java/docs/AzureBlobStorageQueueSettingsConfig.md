

# AzureBlobStorageQueueSettingsConfig

Azure Blob Storage Queue settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clientId** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**compression** | [**CompressionEnum**](#CompressionEnum) | Compression of the referenced blobs. |  |
|**format** | [**FormatEnum**](#FormatEnum) | File format of the referenced blobs. |  |
|**keyFilter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  |  [optional] |
|**queueUrl** | **String** | Full URL of the Storage Queue that Event Grid delivers BlobCreated events to, e.g. https://mystorageaccount.queue.core.windows.net/blob-events. |  |
|**recordLocation** | **String** | Record location within each parsed blob. JSON only; empty &#x3D; whole record. |  [optional] |
|**tenantId** | **String** | The Azure Entra ID tenant (directory) ID. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic data for testing, instead of connecting to a real data source. |  [optional] |
|**withMetadata** | **Boolean** | Whether to annotate each record with its source account/container/blob under &#x60;_monad_metadata&#x60;. |  [optional] |



## Enum: CompressionEnum

| Name | Value |
|---- | -----|
| AUTO | &quot;auto&quot; |
| GZIP | &quot;gzip&quot; |
| NONE | &quot;none&quot; |



## Enum: FormatEnum

| Name | Value |
|---- | -----|
| CSV | &quot;csv&quot; |
| DELIMITED | &quot;delimited&quot; |
| JSON | &quot;json&quot; |
| JSONL | &quot;jsonl&quot; |
| WSV | &quot;wsv&quot; |



