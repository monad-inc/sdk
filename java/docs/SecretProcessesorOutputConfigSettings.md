

# SecretProcessesorOutputConfigSettings


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountUrl** | **String** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. |  [optional] |
|**batchConfig** | [**BatchConfigBatchConfig**](BatchConfigBatchConfig.md) |  |  |
|**compression** | [**CompressionEnum**](#CompressionEnum) | Compression applied before upload. Scanner indexes both uncompressed and gzip objects. |  |
|**container** | **String** | A container organizes a set of blobs, similar to a directory in a file system. |  [optional] |
|**formatConfig** | [**FormatterFormatConfig**](FormatterFormatConfig.md) |  |  [optional] |
|**partitionFormat** | **String** | Directory structure used to partition stored objects. |  [optional] |
|**prefix** | **String** | Optional prefix for S3 object keys. Should match the prefix on the Scanner source. |  [optional] |
|**messageGroupId** | **String** | The message group ID for FIFO queues. This is required for FIFO queues. |  [optional] |
|**queueType** | **AwssqsoutputQueueType** |  |  [optional] |
|**queueUrl** | **String** | The URL of the SQS queue to poll for messages. |  [optional] |
|**region** | **String** | The AWS region where the S3 bucket is located. |  |
|**roleArn** | **String** | The Amazon Resource Name (ARN) of the IAM role to assume which grants access to the S3 bucket |  [optional] |
|**dataset** | **String** | The name of the BigQuery dataset where the table resides |  [optional] |
|**bucket** | **String** | The S3 bucket in your AWS account that Scanner indexes. |  |
|**projectId** | **String** |  |  |
|**table** | **String** | The name of the table in Snowflake where the data will be written. If the table doesn&#39;t exist, the connector will create it. |  |
|**applicationName** | **String** | ApplicationName is stamped on every record. Coralogix uses this to separate environments/tenants. |  |
|**communication** | [**IbmQradarCommunicationConfig**](IbmQradarCommunicationConfig.md) |  |  [optional] |
|**subsystemName** | **String** | SubsystemName is stamped on every record. Coralogix uses this to separate components within an application. |  |
|**timestampRecordLocation** | **String** | TimestampRecordLocation is an optional JSONPath (&#x60;$.event.time&#x60;) or gjson path pointing at the timestamp field inside each incoming record. When unset the connector stamps the current time on every record; when set the connector reads the field, and sends a record whose value is missing or can&#39;t be used without a timestamp. |  [optional] |
|**ingressAddress** | **String** | Your group&#39;s ingress address found in your group information panel. This is the hostname where your Cribl instance is accessible. |  [optional] |
|**path** | **String** | The path you&#39;ve set for your HTTP Source&#39;s HTTP Event API. This is the endpoint path where data will be sent. Note: You do not need to append &#x60;_bulk&#x60; to this path as the connector already does this for you. |  [optional] |
|**port** | **String** | The port of the Splunk instance. |  |
|**catalog** | **String** | The Unity Catalog name |  |
|**schema** | **String** | The schema within the database that contains the target pipe. |  |
|**serverHostname** | **String** | The Databricks workspace hostname (e.g. adb-1234567890.azuredatabricks.net) |  |
|**writeMode** | [**DatabricksLakehouseWriteMode**](DatabricksLakehouseWriteMode.md) |  |  |
|**clientId** | **String** | The application (client) ID registered in Microsoft Entra. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**ddsource** | **String** | The integration name associated with your log: the technology from which the log originated. When it matches an integration name, Datadog automatically installs the corresponding parsers and facets. |  [optional] |
|**ddtags** | **List&lt;String&gt;** | Tags associated with your logs. |  [optional] |
|**domainUrl** | **String** | The base domain of the Datadog API (e.g., us5.datadoghq.com). Logs are sent to https://http-intake.logs.&lt;DOMAIN_URL&gt;/api/v2/logs |  [optional] |
|**hostname** | **String** | The name of the originating host of the log. |  [optional] |
|**service** | **String** | The name of the application or service generating the log events. It is used to switch from Logs to APM, so make sure you define the same value when you use both products. |  [optional] |
|**timestampField** | **String** | Optional JSON path to the event timestamp in each record, sent as the event&#39;s time. Records where it is missing, unparseable or out of range are sent without a time, so Splunk uses the time it received them. |  [optional] |
|**authConfig** | [**SlackAuthConfig**](SlackAuthConfig.md) |  |  [optional] |
|**authType** | **String** |  |  [optional] |
|**cloudId** | **String** |  |  [optional] |
|**connectionConfig** | [**ElasticsearchConnectionConfig**](ElasticsearchConnectionConfig.md) |  |  [optional] |
|**connectionType** | **String** |  |  [optional] |
|**index** | **String** | The name of the index to write to. |  |
|**insecureSkipVerify** | **Boolean** | Whether to skip TLS certificate verification (not recommended for production). |  [optional] |
|**url** | **String** | The URL of the Wazuh indexer API (must start with https). |  |
|**username** | **String** | The username for authenticating with the Wazuh indexer. |  |
|**format** | [**ScannerFormatConfig**](ScannerFormatConfig.md) |  |  [optional] |
|**collectionTimePath** | **String** |  |  |
|**compress** | **Boolean** |  |  [optional] |
|**credentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**endpoint** | **String** | Base URL of the Tsuga cluster&#39;s intake, e.g. https://intake.&lt;cluster&gt;.tsuga.com |  |
|**environmentNamespace** | **String** |  |  [optional] |
|**forwarder** | **String** |  |  [optional] |
|**instanceId** | **String** |  |  |
|**logEntryTimePath** | **String** |  |  |
|**logType** | **String** |  |  |
|**headers** | [**List&lt;KafkaKafkaHeader&gt;**](KafkaKafkaHeader.md) | Static headers to add to each Kafka message |  [optional] |
|**maxBatchDataSize** | **Integer** | The maximum size in KB of each request body. This does not affect the single payload structure. |  [optional] |
|**maxBatchRecordCount** | **Integer** | The maximum number of records to include in a single batch. For single payload structure, this is automatically set to 1. For other payload structures, this determines the maximum number of records sent in a single request. |  [optional] |
|**method** | **String** | The HTTP method to use for requests (GET, POST, PUT, PATCH, or DELETE). |  [optional] |
|**payloadStructure** | **HttpPayloadStructure** |  |  [optional] |
|**rateLimit** | **Integer** | Maximum number of requests per second to send to the endpoint. |  [optional] |
|**tlsSkipVerify** | **Boolean** |  |  [optional] |
|**wrapperKey** | **String** | The key to use for wrapping the payload when PayloadStructure is set to &#39;wrapped&#39;. |  [optional] |
|**auth** | [**ScannerAuthConfig**](ScannerAuthConfig.md) |  |  |
|**host** | **String** | The host set on every event, used as-is. If left empty, the token&#39;s default host applies. |  |
|**token** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**transform** | **String** | Optional transform schema Hydrolix should apply when handling payloads. Sent as the &#x60;X-Hdx-Transform&#x60; header. |  [optional] |
|**eventFormat** | [**IbmQradarEventFormatConfig**](IbmQradarEventFormatConfig.md) |  |  [optional] |
|**acks** | **KafkaAcks** |  |  [optional] |
|**bootstrapServers** | **String** | Comma-separated list of Kafka broker addresses (host:port) |  [optional] |
|**compressionType** | **KafkaCompressionType** |  |  [optional] |
|**messageKeyField** | **String** | JSON field path to extract as the Kafka message key (uses gjson syntax) |  [optional] |
|**payloadFormat** | **KafkaPayloadFormat** |  |  [optional] |
|**retries** | **Integer** | Number of retry attempts for failed writes |  [optional] |
|**saslMechanism** | **KafkaSaslMechanism** |  |  [optional] |
|**securityProtocol** | **KafkaSecurityProtocol** |  |  [optional] |
|**topic** | **String** | The Kafka topic to publish messages to |  [optional] |
|**keyField** | **String** | The field in the incoming record to use as the key |  [optional] |
|**ttl** | **Integer** | Time-to-live in seconds for stored key-value pairs, between 5 seconds and 48 hours |  [optional] |
|**valueField** | **String** |  |  [optional] |
|**skipSslVerification** | **Boolean** | Whether to skip SSL certificate verification (useful for self-signed certificates or development environments) |  [optional] |
|**usePathStyle** | **Boolean** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. |  [optional] |
|**authMode** | **String** | Not exposed in the config meta; present only to reject AWS role auth submitted via the API. |  [optional] |
|**alertsConfig** | [**PagerdutyAlertsConfig**](PagerdutyAlertsConfig.md) |  |  [optional] |
|**defaultEventType** | **PagerdutyEventType** |  |  [optional] |
|**summaryConfig** | [**PagerdutySummaryConfig**](PagerdutySummaryConfig.md) |  |  [optional] |
|**httpIngestUrl** | **String** |  |  [optional] |
|**columnNames** | **List&lt;String&gt;** | The column names to write data to, must match the root fields of the data If not provided all root fields will be used |  [optional] |
|**database** | **String** | The Snowflake database that contains the target pipe. |  |
|**user** | **String** | The username of the Snowflake account used to authenticate. The user&#39;s DEFAULT_ROLE must be set to a role with access to the pipe. |  |
|**labelFields** | **List&lt;String&gt;** |  |  [optional] |
|**metricName** | [**PrometheusMetricNameConfig**](PrometheusMetricNameConfig.md) |  |  [optional] |
|**webhookUrl** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**bearerToken** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**webhookId** | **String** | The RunReveal webhook ID. Only the ID — not the full URL shown in the RunReveal UI. |  |
|**bucketUrl** | **String** | The name of the S3 bucket where data will be stored |  [optional] |
|**parquetFormat** | [**ParquetParquetFormatter**](ParquetParquetFormatter.md) |  |  [optional] |
|**sourceAccountDetails** | [**SecurityLakeSourceAccountDetails**](SecurityLakeSourceAccountDetails.md) |  |  [optional] |
|**sourceSystem** | **String** | Free-form label identifying the source system in Sentinel. Must NOT be \&quot;Microsoft Sentinel\&quot; — that value is restricted by the API. |  |
|**tenantId** | **String** | The Microsoft Entra tenant (directory) ID. |  |
|**workspaceId** | **String** | The Log Analytics workspace ID (GUID) that will store the STIX objects. |  |
|**dcrConfig** | [**Sentinelv2DCRConfig**](Sentinelv2DCRConfig.md) |  |  [optional] |
|**ruleId** | **String** | Deprecated: RuleID is the legacy v1 top-level rule id. It is retained so a v1-shaped config still works against the v2 connector; when set with no DCRConfig it is treated as manual mode against this rule id. |  [optional] |
|**streamName** | **String** | The name of the data stream defined in the Data Collection Rule. |  |
|**messageTemplate** | **String** |  |  [optional] |
|**account** | **String** | The unique identifier for your Snowflake account, e.g. &#39;orgname-account_name&#39;. |  |
|**caseInsensitivity** | **Boolean** | Treat column names as case-insensitive (convert to uppercase) to match Snowflake&#39;s default behavior. |  [optional] |
|**role** | **String** | The name of the Role your service account was granted which can access your resources. |  [optional] |
|**stage** | **String** | The name of the Snowflake stage where the data will be copied to. The connector creates or replaces the stage. |  [optional] |
|**warehouse** | **String** | The Snowflake virtual warehouse to use for executing queries and processing data. |  [optional] |
|**channelPrefix** | **String** | Optional prefix for the channel name. Channels are named \&quot;{prefix}_{instanceID}_{i}\&quot; where instanceID is a fresh random ID per connector instance. |  [optional] |
|**pipe** | **String** | The name of the pre-existing STREAMING pipe (created with DATA_SOURCE(TYPE &#x3D;&gt; &#39;STREAMING&#39;)), or the table&#39;s default pipe \&quot;&lt;TABLE&gt;-STREAMING\&quot;. |  |
|**privateKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**allowInsecure** | **Boolean** | Skip TLS verification. Not recommended outside local testing. |  [optional] |
|**maxRecordSizeMb** | **Integer** | The largest record sent, in MB (1 to 8). A larger record fails and isn&#39;t sent. If left empty, 4. |  [optional] |
|**source** | **String** | The source set on every event, used as-is. If left empty, the token&#39;s default source applies. |  [optional] |
|**sourcetype** | **String** | The sourcetype set on every event, used as-is. If left empty, the token&#39;s default sourcetype applies. |  [optional] |
|**toCreate** | **Boolean** | Ensure this is selected if you want the connector to create the index for you. If you are using a pre-existing index, please leave this deselected. Read our docs for more context on Splunk token &amp; Index scoping. |  [optional] |
|**sourceMetadata** | [**SumologicSourceMetadata**](SumologicSourceMetadata.md) |  |  [optional] |
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**enableCompression** | **Boolean** | By default the connector gzips the request body and sends &#x60;Content-Encoding: gzip&#x60;. Set true to send uncompressed instead. This MUST match the HTTP Log Collector&#39;s Compression setting in the XSIAM UI. |  [optional] |
|**tenantFqdn** | **String** | The XSIAM tenant API FQDN, hostname only (no scheme, no path). |  |



## Enum: CompressionEnum

| Name | Value |
|---- | -----|
| NONE | &quot;none&quot; |
| GZIP | &quot;gzip&quot; |



