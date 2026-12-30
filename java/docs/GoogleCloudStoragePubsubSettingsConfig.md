

# GoogleCloudStoragePubsubSettingsConfig

Google Cloud Storage via Pub/Sub settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**compression** | [**CompressionEnum**](#CompressionEnum) | Compression of the referenced objects. |  |
|**credentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**format** | [**FormatEnum**](#FormatEnum) | File format of the referenced objects. |  |
|**keyFilter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  |  [optional] |
|**projectId** | **String** | The GCP project ID that contains the Pub/Sub subscription. |  |
|**recordLocation** | **String** | Record location within each parsed object. JSON only; empty &#x3D; whole record. |  [optional] |
|**subscription** | **String** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. |  |
|**withMetadata** | **Boolean** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. |  [optional] |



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



