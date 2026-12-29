# SecretProcessesorOutputConfigSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountUrl** | Pointer to **string** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**BatchConfig** | [**BatchConfigBatchConfig**](BatchConfigBatchConfig.md) |  | 
**Compression** | **string** | Compression applied before upload. Scanner indexes both uncompressed and gzip objects. | 
**Container** | Pointer to **string** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**FormatConfig** | Pointer to [**FormatterFormatConfig**](FormatterFormatConfig.md) |  | [optional] 
**PartitionFormat** | Pointer to **string** | Directory structure used to partition stored objects. | [optional] 
**Prefix** | Pointer to **string** | Optional prefix for S3 object keys. Should match the prefix on the Scanner source. | [optional] 
**MessageGroupId** | Pointer to **string** | The message group ID for FIFO queues. This is required for FIFO queues. | [optional] 
**QueueType** | Pointer to [**AwssqsoutputQueueType**](AwssqsoutputQueueType.md) |  | [optional] 
**QueueUrl** | Pointer to **string** | The URL of the SQS queue to poll for messages. | [optional] 
**Region** | **string** | The AWS region where the S3 bucket is located. | 
**RoleArn** | Pointer to **string** | The Amazon Resource Name (ARN) of the IAM role to assume which grants access to the S3 bucket | [optional] 
**Dataset** | Pointer to **string** | The name of the BigQuery dataset where the table resides | [optional] 
**Bucket** | **string** | The S3 bucket in your AWS account that Scanner indexes. | 
**ProjectId** | **string** |  | 
**Table** | **string** | The name of the table in Snowflake where the data will be written. If the table doesn&#39;t exist, the connector will create it. | 
**ApplicationName** | **string** | ApplicationName is stamped on every record. Coralogix uses this to separate environments/tenants. | 
**Communication** | Pointer to [**IbmQradarCommunicationConfig**](IbmQradarCommunicationConfig.md) |  | [optional] 
**SubsystemName** | **string** | SubsystemName is stamped on every record. Coralogix uses this to separate components within an application. | 
**TimestampRecordLocation** | Pointer to **string** | TimestampRecordLocation is an optional JSONPath (&#x60;$.event.time&#x60;) or gjson path pointing at the timestamp field inside each incoming record. When unset the connector stamps the current time on every record; when set the connector reads the field, and sends a record whose value is missing or can&#39;t be used without a timestamp. | [optional] 
**IngressAddress** | Pointer to **string** | Your group&#39;s ingress address found in your group information panel. This is the hostname where your Cribl instance is accessible. | [optional] 
**Path** | Pointer to **string** | The path you&#39;ve set for your HTTP Source&#39;s HTTP Event API. This is the endpoint path where data will be sent. Note: You do not need to append &#x60;_bulk&#x60; to this path as the connector already does this for you. | [optional] 
**Port** | **string** | The port of the Splunk instance. | 
**Catalog** | **string** | The Unity Catalog name | 
**Schema** | **string** | The schema within the database that contains the target pipe. | 
**ServerHostname** | **string** | The Databricks workspace hostname (e.g. adb-1234567890.azuredatabricks.net) | 
**WriteMode** | [**DatabricksLakehouseWriteMode**](DatabricksLakehouseWriteMode.md) |  | 
**ClientId** | **string** | The application (client) ID registered in Microsoft Entra. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Ddsource** | Pointer to **string** | The integration name associated with your log: the technology from which the log originated. When it matches an integration name, Datadog automatically installs the corresponding parsers and facets. | [optional] 
**Ddtags** | Pointer to **[]string** | Tags associated with your logs. | [optional] 
**DomainUrl** | Pointer to **string** | The base domain of the Datadog API (e.g., us5.datadoghq.com). Logs are sent to https://http-intake.logs.&lt;DOMAIN_URL&gt;/api/v2/logs | [optional] 
**Hostname** | Pointer to **string** | The name of the originating host of the log. | [optional] 
**Service** | Pointer to **string** | The name of the application or service generating the log events. It is used to switch from Logs to APM, so make sure you define the same value when you use both products. | [optional] 
**TimestampField** | Pointer to **string** | Optional JSON path to the event timestamp in each record, sent as the event&#39;s time. Records where it is missing, unparseable or out of range are sent without a time, so Splunk uses the time it received them. | [optional] 
**AuthConfig** | Pointer to [**SlackAuthConfig**](SlackAuthConfig.md) |  | [optional] 
**AuthType** | Pointer to **string** |  | [optional] 
**CloudId** | Pointer to **string** |  | [optional] 
**ConnectionConfig** | Pointer to [**ElasticsearchConnectionConfig**](ElasticsearchConnectionConfig.md) |  | [optional] 
**ConnectionType** | Pointer to **string** |  | [optional] 
**Index** | **string** | The name of the index to write to. | 
**InsecureSkipVerify** | Pointer to **bool** | Whether to skip TLS certificate verification (not recommended for production). | [optional] 
**Url** | **string** | The URL of the Wazuh indexer API (must start with https). | 
**Username** | **string** | The username for authenticating with the Wazuh indexer. | 
**Format** | Pointer to [**ScannerFormatConfig**](ScannerFormatConfig.md) |  | [optional] 
**CollectionTimePath** | **string** |  | 
**Compress** | Pointer to **bool** |  | [optional] 
**CredentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Endpoint** | **string** | Base URL of the Tsuga cluster&#39;s intake, e.g. https://intake.&lt;cluster&gt;.tsuga.com | 
**EnvironmentNamespace** | Pointer to **string** |  | [optional] 
**Forwarder** | Pointer to **string** |  | [optional] 
**InstanceId** | **string** |  | 
**LogEntryTimePath** | **string** |  | 
**LogType** | **string** |  | 
**Headers** | Pointer to [**[]KafkaKafkaHeader**](KafkaKafkaHeader.md) | Static headers to add to each Kafka message | [optional] 
**MaxBatchDataSize** | Pointer to **int32** | The maximum size in KB of each request body. This does not affect the single payload structure. | [optional] 
**MaxBatchRecordCount** | Pointer to **int32** | The maximum number of records to include in a single batch. For single payload structure, this is automatically set to 1. For other payload structures, this determines the maximum number of records sent in a single request. | [optional] 
**Method** | Pointer to **string** | The HTTP method to use for requests (GET, POST, PUT, PATCH, or DELETE). | [optional] 
**PayloadStructure** | Pointer to [**HttpPayloadStructure**](HttpPayloadStructure.md) |  | [optional] 
**RateLimit** | Pointer to **int32** | Maximum number of requests per second to send to the endpoint. | [optional] 
**TlsSkipVerify** | Pointer to **bool** |  | [optional] 
**WrapperKey** | Pointer to **string** | The key to use for wrapping the payload when PayloadStructure is set to &#39;wrapped&#39;. | [optional] 
**Auth** | [**ScannerAuthConfig**](ScannerAuthConfig.md) |  | 
**Host** | **string** | The host set on every event, used as-is. If left empty, the token&#39;s default host applies. | 
**Token** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**Transform** | Pointer to **string** | Optional transform schema Hydrolix should apply when handling payloads. Sent as the &#x60;X-Hdx-Transform&#x60; header. | [optional] 
**EventFormat** | Pointer to [**IbmQradarEventFormatConfig**](IbmQradarEventFormatConfig.md) |  | [optional] 
**Acks** | Pointer to [**KafkaAcks**](KafkaAcks.md) |  | [optional] 
**BootstrapServers** | Pointer to **string** | Comma-separated list of Kafka broker addresses (host:port) | [optional] 
**CompressionType** | Pointer to [**KafkaCompressionType**](KafkaCompressionType.md) |  | [optional] 
**MessageKeyField** | Pointer to **string** | JSON field path to extract as the Kafka message key (uses gjson syntax) | [optional] 
**PayloadFormat** | Pointer to [**KafkaPayloadFormat**](KafkaPayloadFormat.md) |  | [optional] 
**Retries** | Pointer to **int32** | Number of retry attempts for failed writes | [optional] 
**SaslMechanism** | Pointer to [**KafkaSaslMechanism**](KafkaSaslMechanism.md) |  | [optional] 
**SecurityProtocol** | Pointer to [**KafkaSecurityProtocol**](KafkaSecurityProtocol.md) |  | [optional] 
**Topic** | Pointer to **string** | The Kafka topic to publish messages to | [optional] 
**KeyField** | Pointer to **string** | The field in the incoming record to use as the key | [optional] 
**Ttl** | Pointer to **int32** | Time-to-live in seconds for stored key-value pairs, between 5 seconds and 48 hours | [optional] 
**ValueField** | Pointer to **string** |  | [optional] 
**SkipSslVerification** | Pointer to **bool** | Whether to skip SSL certificate verification (useful for self-signed certificates or development environments) | [optional] 
**UsePathStyle** | Pointer to **bool** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. | [optional] 
**AuthMode** | Pointer to **string** | Not exposed in the config meta; present only to reject AWS role auth submitted via the API. | [optional] 
**AlertsConfig** | Pointer to [**PagerdutyAlertsConfig**](PagerdutyAlertsConfig.md) |  | [optional] 
**DefaultEventType** | Pointer to [**PagerdutyEventType**](PagerdutyEventType.md) |  | [optional] 
**SummaryConfig** | Pointer to [**PagerdutySummaryConfig**](PagerdutySummaryConfig.md) |  | [optional] 
**HttpIngestUrl** | Pointer to **string** |  | [optional] 
**ColumnNames** | Pointer to **[]string** | The column names to write data to, must match the root fields of the data If not provided all root fields will be used | [optional] 
**Database** | **string** | The Snowflake database that contains the target pipe. | 
**User** | **string** | The username of the Snowflake account used to authenticate. The user&#39;s DEFAULT_ROLE must be set to a role with access to the pipe. | 
**LabelFields** | Pointer to **[]string** |  | [optional] 
**MetricName** | Pointer to [**PrometheusMetricNameConfig**](PrometheusMetricNameConfig.md) |  | [optional] 
**WebhookUrl** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BearerToken** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**WebhookId** | **string** | The RunReveal webhook ID. Only the ID — not the full URL shown in the RunReveal UI. | 
**BucketUrl** | Pointer to **string** | The name of the S3 bucket where data will be stored | [optional] 
**ParquetFormat** | Pointer to [**ParquetParquetFormatter**](ParquetParquetFormatter.md) |  | [optional] 
**SourceAccountDetails** | Pointer to [**SecurityLakeSourceAccountDetails**](SecurityLakeSourceAccountDetails.md) |  | [optional] 
**SourceSystem** | **string** | Free-form label identifying the source system in Sentinel. Must NOT be \&quot;Microsoft Sentinel\&quot; — that value is restricted by the API. | 
**TenantId** | **string** | The Microsoft Entra tenant (directory) ID. | 
**WorkspaceId** | **string** | The Log Analytics workspace ID (GUID) that will store the STIX objects. | 
**DcrConfig** | Pointer to [**Sentinelv2DCRConfig**](Sentinelv2DCRConfig.md) |  | [optional] 
**RuleId** | Pointer to **string** | Deprecated: RuleID is the legacy v1 top-level rule id. It is retained so a v1-shaped config still works against the v2 connector; when set with no DCRConfig it is treated as manual mode against this rule id. | [optional] 
**StreamName** | **string** | The name of the data stream defined in the Data Collection Rule. | 
**MessageTemplate** | Pointer to **string** |  | [optional] 
**Account** | **string** | The unique identifier for your Snowflake account, e.g. &#39;orgname-account_name&#39;. | 
**CaseInsensitivity** | Pointer to **bool** | Treat column names as case-insensitive (convert to uppercase) to match Snowflake&#39;s default behavior. | [optional] 
**Role** | Pointer to **string** | The name of the Role your service account was granted which can access your resources. | [optional] 
**Stage** | Pointer to **string** | The name of the Snowflake stage where the data will be copied to. The connector creates or replaces the stage. | [optional] 
**Warehouse** | Pointer to **string** | The Snowflake virtual warehouse to use for executing queries and processing data. | [optional] 
**ChannelPrefix** | Pointer to **string** | Optional prefix for the channel name. Channels are named \&quot;{prefix}_{instanceID}_{i}\&quot; where instanceID is a fresh random ID per connector instance. | [optional] 
**Pipe** | **string** | The name of the pre-existing STREAMING pipe (created with DATA_SOURCE(TYPE &#x3D;&gt; &#39;STREAMING&#39;)), or the table&#39;s default pipe \&quot;&lt;TABLE&gt;-STREAMING\&quot;. | 
**PrivateKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**AllowInsecure** | Pointer to **bool** | Skip TLS verification. Not recommended outside local testing. | [optional] 
**MaxRecordSizeMb** | Pointer to **int32** | The largest record sent, in MB (1 to 8). A larger record fails and isn&#39;t sent. If left empty, 4. | [optional] 
**Source** | Pointer to **string** | The source set on every event, used as-is. If left empty, the token&#39;s default source applies. | [optional] 
**Sourcetype** | Pointer to **string** | The sourcetype set on every event, used as-is. If left empty, the token&#39;s default sourcetype applies. | [optional] 
**ToCreate** | Pointer to **bool** | Ensure this is selected if you want the connector to create the index for you. If you are using a pre-existing index, please leave this deselected. Read our docs for more context on Splunk token &amp; Index scoping. | [optional] 
**SourceMetadata** | Pointer to [**SumologicSourceMetadata**](SumologicSourceMetadata.md) |  | [optional] 
**ApiKey** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**EnableCompression** | Pointer to **bool** | By default the connector gzips the request body and sends &#x60;Content-Encoding: gzip&#x60;. Set true to send uncompressed instead. This MUST match the HTTP Log Collector&#39;s Compression setting in the XSIAM UI. | [optional] 
**TenantFqdn** | **string** | The XSIAM tenant API FQDN, hostname only (no scheme, no path). | 

## Methods

### NewSecretProcessesorOutputConfigSettings

`func NewSecretProcessesorOutputConfigSettings(batchConfig BatchConfigBatchConfig, compression string, region string, bucket string, projectId string, table string, applicationName string, subsystemName string, port string, catalog string, schema string, serverHostname string, writeMode DatabricksLakehouseWriteMode, clientId string, clientSecret ModelsSecret, index string, url string, username string, collectionTimePath string, credentialsJson ModelsSecret, endpoint string, instanceId string, logEntryTimePath string, logType string, auth ScannerAuthConfig, host string, database string, user string, webhookUrl ModelsSecret, webhookId string, sourceSystem string, tenantId string, workspaceId string, streamName string, account string, pipe string, privateKey ModelsSecret, tenantFqdn string, ) *SecretProcessesorOutputConfigSettings`

NewSecretProcessesorOutputConfigSettings instantiates a new SecretProcessesorOutputConfigSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecretProcessesorOutputConfigSettingsWithDefaults

`func NewSecretProcessesorOutputConfigSettingsWithDefaults() *SecretProcessesorOutputConfigSettings`

NewSecretProcessesorOutputConfigSettingsWithDefaults instantiates a new SecretProcessesorOutputConfigSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountUrl

`func (o *SecretProcessesorOutputConfigSettings) GetAccountUrl() string`

GetAccountUrl returns the AccountUrl field if non-nil, zero value otherwise.

### GetAccountUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetAccountUrlOk() (*string, bool)`

GetAccountUrlOk returns a tuple with the AccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountUrl

`func (o *SecretProcessesorOutputConfigSettings) SetAccountUrl(v string)`

SetAccountUrl sets AccountUrl field to given value.

### HasAccountUrl

`func (o *SecretProcessesorOutputConfigSettings) HasAccountUrl() bool`

HasAccountUrl returns a boolean if a field has been set.

### GetBatchConfig

`func (o *SecretProcessesorOutputConfigSettings) GetBatchConfig() BatchConfigBatchConfig`

GetBatchConfig returns the BatchConfig field if non-nil, zero value otherwise.

### GetBatchConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetBatchConfigOk() (*BatchConfigBatchConfig, bool)`

GetBatchConfigOk returns a tuple with the BatchConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBatchConfig

`func (o *SecretProcessesorOutputConfigSettings) SetBatchConfig(v BatchConfigBatchConfig)`

SetBatchConfig sets BatchConfig field to given value.


### GetCompression

`func (o *SecretProcessesorOutputConfigSettings) GetCompression() string`

GetCompression returns the Compression field if non-nil, zero value otherwise.

### GetCompressionOk

`func (o *SecretProcessesorOutputConfigSettings) GetCompressionOk() (*string, bool)`

GetCompressionOk returns a tuple with the Compression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompression

`func (o *SecretProcessesorOutputConfigSettings) SetCompression(v string)`

SetCompression sets Compression field to given value.


### GetContainer

`func (o *SecretProcessesorOutputConfigSettings) GetContainer() string`

GetContainer returns the Container field if non-nil, zero value otherwise.

### GetContainerOk

`func (o *SecretProcessesorOutputConfigSettings) GetContainerOk() (*string, bool)`

GetContainerOk returns a tuple with the Container field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainer

`func (o *SecretProcessesorOutputConfigSettings) SetContainer(v string)`

SetContainer sets Container field to given value.

### HasContainer

`func (o *SecretProcessesorOutputConfigSettings) HasContainer() bool`

HasContainer returns a boolean if a field has been set.

### GetFormatConfig

`func (o *SecretProcessesorOutputConfigSettings) GetFormatConfig() FormatterFormatConfig`

GetFormatConfig returns the FormatConfig field if non-nil, zero value otherwise.

### GetFormatConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetFormatConfigOk() (*FormatterFormatConfig, bool)`

GetFormatConfigOk returns a tuple with the FormatConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormatConfig

`func (o *SecretProcessesorOutputConfigSettings) SetFormatConfig(v FormatterFormatConfig)`

SetFormatConfig sets FormatConfig field to given value.

### HasFormatConfig

`func (o *SecretProcessesorOutputConfigSettings) HasFormatConfig() bool`

HasFormatConfig returns a boolean if a field has been set.

### GetPartitionFormat

`func (o *SecretProcessesorOutputConfigSettings) GetPartitionFormat() string`

GetPartitionFormat returns the PartitionFormat field if non-nil, zero value otherwise.

### GetPartitionFormatOk

`func (o *SecretProcessesorOutputConfigSettings) GetPartitionFormatOk() (*string, bool)`

GetPartitionFormatOk returns a tuple with the PartitionFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartitionFormat

`func (o *SecretProcessesorOutputConfigSettings) SetPartitionFormat(v string)`

SetPartitionFormat sets PartitionFormat field to given value.

### HasPartitionFormat

`func (o *SecretProcessesorOutputConfigSettings) HasPartitionFormat() bool`

HasPartitionFormat returns a boolean if a field has been set.

### GetPrefix

`func (o *SecretProcessesorOutputConfigSettings) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *SecretProcessesorOutputConfigSettings) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *SecretProcessesorOutputConfigSettings) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *SecretProcessesorOutputConfigSettings) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### GetMessageGroupId

`func (o *SecretProcessesorOutputConfigSettings) GetMessageGroupId() string`

GetMessageGroupId returns the MessageGroupId field if non-nil, zero value otherwise.

### GetMessageGroupIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetMessageGroupIdOk() (*string, bool)`

GetMessageGroupIdOk returns a tuple with the MessageGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageGroupId

`func (o *SecretProcessesorOutputConfigSettings) SetMessageGroupId(v string)`

SetMessageGroupId sets MessageGroupId field to given value.

### HasMessageGroupId

`func (o *SecretProcessesorOutputConfigSettings) HasMessageGroupId() bool`

HasMessageGroupId returns a boolean if a field has been set.

### GetQueueType

`func (o *SecretProcessesorOutputConfigSettings) GetQueueType() AwssqsoutputQueueType`

GetQueueType returns the QueueType field if non-nil, zero value otherwise.

### GetQueueTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetQueueTypeOk() (*AwssqsoutputQueueType, bool)`

GetQueueTypeOk returns a tuple with the QueueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueType

`func (o *SecretProcessesorOutputConfigSettings) SetQueueType(v AwssqsoutputQueueType)`

SetQueueType sets QueueType field to given value.

### HasQueueType

`func (o *SecretProcessesorOutputConfigSettings) HasQueueType() bool`

HasQueueType returns a boolean if a field has been set.

### GetQueueUrl

`func (o *SecretProcessesorOutputConfigSettings) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *SecretProcessesorOutputConfigSettings) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.

### HasQueueUrl

`func (o *SecretProcessesorOutputConfigSettings) HasQueueUrl() bool`

HasQueueUrl returns a boolean if a field has been set.

### GetRegion

`func (o *SecretProcessesorOutputConfigSettings) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *SecretProcessesorOutputConfigSettings) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *SecretProcessesorOutputConfigSettings) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetRoleArn

`func (o *SecretProcessesorOutputConfigSettings) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *SecretProcessesorOutputConfigSettings) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *SecretProcessesorOutputConfigSettings) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *SecretProcessesorOutputConfigSettings) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetDataset

`func (o *SecretProcessesorOutputConfigSettings) GetDataset() string`

GetDataset returns the Dataset field if non-nil, zero value otherwise.

### GetDatasetOk

`func (o *SecretProcessesorOutputConfigSettings) GetDatasetOk() (*string, bool)`

GetDatasetOk returns a tuple with the Dataset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataset

`func (o *SecretProcessesorOutputConfigSettings) SetDataset(v string)`

SetDataset sets Dataset field to given value.

### HasDataset

`func (o *SecretProcessesorOutputConfigSettings) HasDataset() bool`

HasDataset returns a boolean if a field has been set.

### GetBucket

`func (o *SecretProcessesorOutputConfigSettings) GetBucket() string`

GetBucket returns the Bucket field if non-nil, zero value otherwise.

### GetBucketOk

`func (o *SecretProcessesorOutputConfigSettings) GetBucketOk() (*string, bool)`

GetBucketOk returns a tuple with the Bucket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucket

`func (o *SecretProcessesorOutputConfigSettings) SetBucket(v string)`

SetBucket sets Bucket field to given value.


### GetProjectId

`func (o *SecretProcessesorOutputConfigSettings) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *SecretProcessesorOutputConfigSettings) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetTable

`func (o *SecretProcessesorOutputConfigSettings) GetTable() string`

GetTable returns the Table field if non-nil, zero value otherwise.

### GetTableOk

`func (o *SecretProcessesorOutputConfigSettings) GetTableOk() (*string, bool)`

GetTableOk returns a tuple with the Table field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTable

`func (o *SecretProcessesorOutputConfigSettings) SetTable(v string)`

SetTable sets Table field to given value.


### GetApplicationName

`func (o *SecretProcessesorOutputConfigSettings) GetApplicationName() string`

GetApplicationName returns the ApplicationName field if non-nil, zero value otherwise.

### GetApplicationNameOk

`func (o *SecretProcessesorOutputConfigSettings) GetApplicationNameOk() (*string, bool)`

GetApplicationNameOk returns a tuple with the ApplicationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationName

`func (o *SecretProcessesorOutputConfigSettings) SetApplicationName(v string)`

SetApplicationName sets ApplicationName field to given value.


### GetCommunication

`func (o *SecretProcessesorOutputConfigSettings) GetCommunication() IbmQradarCommunicationConfig`

GetCommunication returns the Communication field if non-nil, zero value otherwise.

### GetCommunicationOk

`func (o *SecretProcessesorOutputConfigSettings) GetCommunicationOk() (*IbmQradarCommunicationConfig, bool)`

GetCommunicationOk returns a tuple with the Communication field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunication

`func (o *SecretProcessesorOutputConfigSettings) SetCommunication(v IbmQradarCommunicationConfig)`

SetCommunication sets Communication field to given value.

### HasCommunication

`func (o *SecretProcessesorOutputConfigSettings) HasCommunication() bool`

HasCommunication returns a boolean if a field has been set.

### GetSubsystemName

`func (o *SecretProcessesorOutputConfigSettings) GetSubsystemName() string`

GetSubsystemName returns the SubsystemName field if non-nil, zero value otherwise.

### GetSubsystemNameOk

`func (o *SecretProcessesorOutputConfigSettings) GetSubsystemNameOk() (*string, bool)`

GetSubsystemNameOk returns a tuple with the SubsystemName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubsystemName

`func (o *SecretProcessesorOutputConfigSettings) SetSubsystemName(v string)`

SetSubsystemName sets SubsystemName field to given value.


### GetTimestampRecordLocation

`func (o *SecretProcessesorOutputConfigSettings) GetTimestampRecordLocation() string`

GetTimestampRecordLocation returns the TimestampRecordLocation field if non-nil, zero value otherwise.

### GetTimestampRecordLocationOk

`func (o *SecretProcessesorOutputConfigSettings) GetTimestampRecordLocationOk() (*string, bool)`

GetTimestampRecordLocationOk returns a tuple with the TimestampRecordLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestampRecordLocation

`func (o *SecretProcessesorOutputConfigSettings) SetTimestampRecordLocation(v string)`

SetTimestampRecordLocation sets TimestampRecordLocation field to given value.

### HasTimestampRecordLocation

`func (o *SecretProcessesorOutputConfigSettings) HasTimestampRecordLocation() bool`

HasTimestampRecordLocation returns a boolean if a field has been set.

### GetIngressAddress

`func (o *SecretProcessesorOutputConfigSettings) GetIngressAddress() string`

GetIngressAddress returns the IngressAddress field if non-nil, zero value otherwise.

### GetIngressAddressOk

`func (o *SecretProcessesorOutputConfigSettings) GetIngressAddressOk() (*string, bool)`

GetIngressAddressOk returns a tuple with the IngressAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngressAddress

`func (o *SecretProcessesorOutputConfigSettings) SetIngressAddress(v string)`

SetIngressAddress sets IngressAddress field to given value.

### HasIngressAddress

`func (o *SecretProcessesorOutputConfigSettings) HasIngressAddress() bool`

HasIngressAddress returns a boolean if a field has been set.

### GetPath

`func (o *SecretProcessesorOutputConfigSettings) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *SecretProcessesorOutputConfigSettings) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *SecretProcessesorOutputConfigSettings) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *SecretProcessesorOutputConfigSettings) HasPath() bool`

HasPath returns a boolean if a field has been set.

### GetPort

`func (o *SecretProcessesorOutputConfigSettings) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *SecretProcessesorOutputConfigSettings) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *SecretProcessesorOutputConfigSettings) SetPort(v string)`

SetPort sets Port field to given value.


### GetCatalog

`func (o *SecretProcessesorOutputConfigSettings) GetCatalog() string`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *SecretProcessesorOutputConfigSettings) GetCatalogOk() (*string, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *SecretProcessesorOutputConfigSettings) SetCatalog(v string)`

SetCatalog sets Catalog field to given value.


### GetSchema

`func (o *SecretProcessesorOutputConfigSettings) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *SecretProcessesorOutputConfigSettings) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *SecretProcessesorOutputConfigSettings) SetSchema(v string)`

SetSchema sets Schema field to given value.


### GetServerHostname

`func (o *SecretProcessesorOutputConfigSettings) GetServerHostname() string`

GetServerHostname returns the ServerHostname field if non-nil, zero value otherwise.

### GetServerHostnameOk

`func (o *SecretProcessesorOutputConfigSettings) GetServerHostnameOk() (*string, bool)`

GetServerHostnameOk returns a tuple with the ServerHostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerHostname

`func (o *SecretProcessesorOutputConfigSettings) SetServerHostname(v string)`

SetServerHostname sets ServerHostname field to given value.


### GetWriteMode

`func (o *SecretProcessesorOutputConfigSettings) GetWriteMode() DatabricksLakehouseWriteMode`

GetWriteMode returns the WriteMode field if non-nil, zero value otherwise.

### GetWriteModeOk

`func (o *SecretProcessesorOutputConfigSettings) GetWriteModeOk() (*DatabricksLakehouseWriteMode, bool)`

GetWriteModeOk returns a tuple with the WriteMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWriteMode

`func (o *SecretProcessesorOutputConfigSettings) SetWriteMode(v DatabricksLakehouseWriteMode)`

SetWriteMode sets WriteMode field to given value.


### GetClientId

`func (o *SecretProcessesorOutputConfigSettings) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *SecretProcessesorOutputConfigSettings) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *SecretProcessesorOutputConfigSettings) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *SecretProcessesorOutputConfigSettings) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *SecretProcessesorOutputConfigSettings) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetDdsource

`func (o *SecretProcessesorOutputConfigSettings) GetDdsource() string`

GetDdsource returns the Ddsource field if non-nil, zero value otherwise.

### GetDdsourceOk

`func (o *SecretProcessesorOutputConfigSettings) GetDdsourceOk() (*string, bool)`

GetDdsourceOk returns a tuple with the Ddsource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDdsource

`func (o *SecretProcessesorOutputConfigSettings) SetDdsource(v string)`

SetDdsource sets Ddsource field to given value.

### HasDdsource

`func (o *SecretProcessesorOutputConfigSettings) HasDdsource() bool`

HasDdsource returns a boolean if a field has been set.

### GetDdtags

`func (o *SecretProcessesorOutputConfigSettings) GetDdtags() []string`

GetDdtags returns the Ddtags field if non-nil, zero value otherwise.

### GetDdtagsOk

`func (o *SecretProcessesorOutputConfigSettings) GetDdtagsOk() (*[]string, bool)`

GetDdtagsOk returns a tuple with the Ddtags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDdtags

`func (o *SecretProcessesorOutputConfigSettings) SetDdtags(v []string)`

SetDdtags sets Ddtags field to given value.

### HasDdtags

`func (o *SecretProcessesorOutputConfigSettings) HasDdtags() bool`

HasDdtags returns a boolean if a field has been set.

### GetDomainUrl

`func (o *SecretProcessesorOutputConfigSettings) GetDomainUrl() string`

GetDomainUrl returns the DomainUrl field if non-nil, zero value otherwise.

### GetDomainUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetDomainUrlOk() (*string, bool)`

GetDomainUrlOk returns a tuple with the DomainUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainUrl

`func (o *SecretProcessesorOutputConfigSettings) SetDomainUrl(v string)`

SetDomainUrl sets DomainUrl field to given value.

### HasDomainUrl

`func (o *SecretProcessesorOutputConfigSettings) HasDomainUrl() bool`

HasDomainUrl returns a boolean if a field has been set.

### GetHostname

`func (o *SecretProcessesorOutputConfigSettings) GetHostname() string`

GetHostname returns the Hostname field if non-nil, zero value otherwise.

### GetHostnameOk

`func (o *SecretProcessesorOutputConfigSettings) GetHostnameOk() (*string, bool)`

GetHostnameOk returns a tuple with the Hostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostname

`func (o *SecretProcessesorOutputConfigSettings) SetHostname(v string)`

SetHostname sets Hostname field to given value.

### HasHostname

`func (o *SecretProcessesorOutputConfigSettings) HasHostname() bool`

HasHostname returns a boolean if a field has been set.

### GetService

`func (o *SecretProcessesorOutputConfigSettings) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *SecretProcessesorOutputConfigSettings) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *SecretProcessesorOutputConfigSettings) SetService(v string)`

SetService sets Service field to given value.

### HasService

`func (o *SecretProcessesorOutputConfigSettings) HasService() bool`

HasService returns a boolean if a field has been set.

### GetTimestampField

`func (o *SecretProcessesorOutputConfigSettings) GetTimestampField() string`

GetTimestampField returns the TimestampField field if non-nil, zero value otherwise.

### GetTimestampFieldOk

`func (o *SecretProcessesorOutputConfigSettings) GetTimestampFieldOk() (*string, bool)`

GetTimestampFieldOk returns a tuple with the TimestampField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestampField

`func (o *SecretProcessesorOutputConfigSettings) SetTimestampField(v string)`

SetTimestampField sets TimestampField field to given value.

### HasTimestampField

`func (o *SecretProcessesorOutputConfigSettings) HasTimestampField() bool`

HasTimestampField returns a boolean if a field has been set.

### GetAuthConfig

`func (o *SecretProcessesorOutputConfigSettings) GetAuthConfig() SlackAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetAuthConfigOk() (*SlackAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *SecretProcessesorOutputConfigSettings) SetAuthConfig(v SlackAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *SecretProcessesorOutputConfigSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetAuthType

`func (o *SecretProcessesorOutputConfigSettings) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *SecretProcessesorOutputConfigSettings) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.

### HasAuthType

`func (o *SecretProcessesorOutputConfigSettings) HasAuthType() bool`

HasAuthType returns a boolean if a field has been set.

### GetCloudId

`func (o *SecretProcessesorOutputConfigSettings) GetCloudId() string`

GetCloudId returns the CloudId field if non-nil, zero value otherwise.

### GetCloudIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetCloudIdOk() (*string, bool)`

GetCloudIdOk returns a tuple with the CloudId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudId

`func (o *SecretProcessesorOutputConfigSettings) SetCloudId(v string)`

SetCloudId sets CloudId field to given value.

### HasCloudId

`func (o *SecretProcessesorOutputConfigSettings) HasCloudId() bool`

HasCloudId returns a boolean if a field has been set.

### GetConnectionConfig

`func (o *SecretProcessesorOutputConfigSettings) GetConnectionConfig() ElasticsearchConnectionConfig`

GetConnectionConfig returns the ConnectionConfig field if non-nil, zero value otherwise.

### GetConnectionConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetConnectionConfigOk() (*ElasticsearchConnectionConfig, bool)`

GetConnectionConfigOk returns a tuple with the ConnectionConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionConfig

`func (o *SecretProcessesorOutputConfigSettings) SetConnectionConfig(v ElasticsearchConnectionConfig)`

SetConnectionConfig sets ConnectionConfig field to given value.

### HasConnectionConfig

`func (o *SecretProcessesorOutputConfigSettings) HasConnectionConfig() bool`

HasConnectionConfig returns a boolean if a field has been set.

### GetConnectionType

`func (o *SecretProcessesorOutputConfigSettings) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *SecretProcessesorOutputConfigSettings) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.

### HasConnectionType

`func (o *SecretProcessesorOutputConfigSettings) HasConnectionType() bool`

HasConnectionType returns a boolean if a field has been set.

### GetIndex

`func (o *SecretProcessesorOutputConfigSettings) GetIndex() string`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *SecretProcessesorOutputConfigSettings) GetIndexOk() (*string, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *SecretProcessesorOutputConfigSettings) SetIndex(v string)`

SetIndex sets Index field to given value.


### GetInsecureSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) GetInsecureSkipVerify() bool`

GetInsecureSkipVerify returns the InsecureSkipVerify field if non-nil, zero value otherwise.

### GetInsecureSkipVerifyOk

`func (o *SecretProcessesorOutputConfigSettings) GetInsecureSkipVerifyOk() (*bool, bool)`

GetInsecureSkipVerifyOk returns a tuple with the InsecureSkipVerify field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInsecureSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) SetInsecureSkipVerify(v bool)`

SetInsecureSkipVerify sets InsecureSkipVerify field to given value.

### HasInsecureSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) HasInsecureSkipVerify() bool`

HasInsecureSkipVerify returns a boolean if a field has been set.

### GetUrl

`func (o *SecretProcessesorOutputConfigSettings) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SecretProcessesorOutputConfigSettings) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetUsername

`func (o *SecretProcessesorOutputConfigSettings) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *SecretProcessesorOutputConfigSettings) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *SecretProcessesorOutputConfigSettings) SetUsername(v string)`

SetUsername sets Username field to given value.


### GetFormat

`func (o *SecretProcessesorOutputConfigSettings) GetFormat() ScannerFormatConfig`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *SecretProcessesorOutputConfigSettings) GetFormatOk() (*ScannerFormatConfig, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *SecretProcessesorOutputConfigSettings) SetFormat(v ScannerFormatConfig)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *SecretProcessesorOutputConfigSettings) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetCollectionTimePath

`func (o *SecretProcessesorOutputConfigSettings) GetCollectionTimePath() string`

GetCollectionTimePath returns the CollectionTimePath field if non-nil, zero value otherwise.

### GetCollectionTimePathOk

`func (o *SecretProcessesorOutputConfigSettings) GetCollectionTimePathOk() (*string, bool)`

GetCollectionTimePathOk returns a tuple with the CollectionTimePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionTimePath

`func (o *SecretProcessesorOutputConfigSettings) SetCollectionTimePath(v string)`

SetCollectionTimePath sets CollectionTimePath field to given value.


### GetCompress

`func (o *SecretProcessesorOutputConfigSettings) GetCompress() bool`

GetCompress returns the Compress field if non-nil, zero value otherwise.

### GetCompressOk

`func (o *SecretProcessesorOutputConfigSettings) GetCompressOk() (*bool, bool)`

GetCompressOk returns a tuple with the Compress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompress

`func (o *SecretProcessesorOutputConfigSettings) SetCompress(v bool)`

SetCompress sets Compress field to given value.

### HasCompress

`func (o *SecretProcessesorOutputConfigSettings) HasCompress() bool`

HasCompress returns a boolean if a field has been set.

### GetCredentialsJson

`func (o *SecretProcessesorOutputConfigSettings) GetCredentialsJson() ModelsSecret`

GetCredentialsJson returns the CredentialsJson field if non-nil, zero value otherwise.

### GetCredentialsJsonOk

`func (o *SecretProcessesorOutputConfigSettings) GetCredentialsJsonOk() (*ModelsSecret, bool)`

GetCredentialsJsonOk returns a tuple with the CredentialsJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentialsJson

`func (o *SecretProcessesorOutputConfigSettings) SetCredentialsJson(v ModelsSecret)`

SetCredentialsJson sets CredentialsJson field to given value.


### GetEndpoint

`func (o *SecretProcessesorOutputConfigSettings) GetEndpoint() string`

GetEndpoint returns the Endpoint field if non-nil, zero value otherwise.

### GetEndpointOk

`func (o *SecretProcessesorOutputConfigSettings) GetEndpointOk() (*string, bool)`

GetEndpointOk returns a tuple with the Endpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpoint

`func (o *SecretProcessesorOutputConfigSettings) SetEndpoint(v string)`

SetEndpoint sets Endpoint field to given value.


### GetEnvironmentNamespace

`func (o *SecretProcessesorOutputConfigSettings) GetEnvironmentNamespace() string`

GetEnvironmentNamespace returns the EnvironmentNamespace field if non-nil, zero value otherwise.

### GetEnvironmentNamespaceOk

`func (o *SecretProcessesorOutputConfigSettings) GetEnvironmentNamespaceOk() (*string, bool)`

GetEnvironmentNamespaceOk returns a tuple with the EnvironmentNamespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentNamespace

`func (o *SecretProcessesorOutputConfigSettings) SetEnvironmentNamespace(v string)`

SetEnvironmentNamespace sets EnvironmentNamespace field to given value.

### HasEnvironmentNamespace

`func (o *SecretProcessesorOutputConfigSettings) HasEnvironmentNamespace() bool`

HasEnvironmentNamespace returns a boolean if a field has been set.

### GetForwarder

`func (o *SecretProcessesorOutputConfigSettings) GetForwarder() string`

GetForwarder returns the Forwarder field if non-nil, zero value otherwise.

### GetForwarderOk

`func (o *SecretProcessesorOutputConfigSettings) GetForwarderOk() (*string, bool)`

GetForwarderOk returns a tuple with the Forwarder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwarder

`func (o *SecretProcessesorOutputConfigSettings) SetForwarder(v string)`

SetForwarder sets Forwarder field to given value.

### HasForwarder

`func (o *SecretProcessesorOutputConfigSettings) HasForwarder() bool`

HasForwarder returns a boolean if a field has been set.

### GetInstanceId

`func (o *SecretProcessesorOutputConfigSettings) GetInstanceId() string`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetInstanceIdOk() (*string, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *SecretProcessesorOutputConfigSettings) SetInstanceId(v string)`

SetInstanceId sets InstanceId field to given value.


### GetLogEntryTimePath

`func (o *SecretProcessesorOutputConfigSettings) GetLogEntryTimePath() string`

GetLogEntryTimePath returns the LogEntryTimePath field if non-nil, zero value otherwise.

### GetLogEntryTimePathOk

`func (o *SecretProcessesorOutputConfigSettings) GetLogEntryTimePathOk() (*string, bool)`

GetLogEntryTimePathOk returns a tuple with the LogEntryTimePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogEntryTimePath

`func (o *SecretProcessesorOutputConfigSettings) SetLogEntryTimePath(v string)`

SetLogEntryTimePath sets LogEntryTimePath field to given value.


### GetLogType

`func (o *SecretProcessesorOutputConfigSettings) GetLogType() string`

GetLogType returns the LogType field if non-nil, zero value otherwise.

### GetLogTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetLogTypeOk() (*string, bool)`

GetLogTypeOk returns a tuple with the LogType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogType

`func (o *SecretProcessesorOutputConfigSettings) SetLogType(v string)`

SetLogType sets LogType field to given value.


### GetHeaders

`func (o *SecretProcessesorOutputConfigSettings) GetHeaders() []KafkaKafkaHeader`

GetHeaders returns the Headers field if non-nil, zero value otherwise.

### GetHeadersOk

`func (o *SecretProcessesorOutputConfigSettings) GetHeadersOk() (*[]KafkaKafkaHeader, bool)`

GetHeadersOk returns a tuple with the Headers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaders

`func (o *SecretProcessesorOutputConfigSettings) SetHeaders(v []KafkaKafkaHeader)`

SetHeaders sets Headers field to given value.

### HasHeaders

`func (o *SecretProcessesorOutputConfigSettings) HasHeaders() bool`

HasHeaders returns a boolean if a field has been set.

### GetMaxBatchDataSize

`func (o *SecretProcessesorOutputConfigSettings) GetMaxBatchDataSize() int32`

GetMaxBatchDataSize returns the MaxBatchDataSize field if non-nil, zero value otherwise.

### GetMaxBatchDataSizeOk

`func (o *SecretProcessesorOutputConfigSettings) GetMaxBatchDataSizeOk() (*int32, bool)`

GetMaxBatchDataSizeOk returns a tuple with the MaxBatchDataSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxBatchDataSize

`func (o *SecretProcessesorOutputConfigSettings) SetMaxBatchDataSize(v int32)`

SetMaxBatchDataSize sets MaxBatchDataSize field to given value.

### HasMaxBatchDataSize

`func (o *SecretProcessesorOutputConfigSettings) HasMaxBatchDataSize() bool`

HasMaxBatchDataSize returns a boolean if a field has been set.

### GetMaxBatchRecordCount

`func (o *SecretProcessesorOutputConfigSettings) GetMaxBatchRecordCount() int32`

GetMaxBatchRecordCount returns the MaxBatchRecordCount field if non-nil, zero value otherwise.

### GetMaxBatchRecordCountOk

`func (o *SecretProcessesorOutputConfigSettings) GetMaxBatchRecordCountOk() (*int32, bool)`

GetMaxBatchRecordCountOk returns a tuple with the MaxBatchRecordCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxBatchRecordCount

`func (o *SecretProcessesorOutputConfigSettings) SetMaxBatchRecordCount(v int32)`

SetMaxBatchRecordCount sets MaxBatchRecordCount field to given value.

### HasMaxBatchRecordCount

`func (o *SecretProcessesorOutputConfigSettings) HasMaxBatchRecordCount() bool`

HasMaxBatchRecordCount returns a boolean if a field has been set.

### GetMethod

`func (o *SecretProcessesorOutputConfigSettings) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *SecretProcessesorOutputConfigSettings) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *SecretProcessesorOutputConfigSettings) SetMethod(v string)`

SetMethod sets Method field to given value.

### HasMethod

`func (o *SecretProcessesorOutputConfigSettings) HasMethod() bool`

HasMethod returns a boolean if a field has been set.

### GetPayloadStructure

`func (o *SecretProcessesorOutputConfigSettings) GetPayloadStructure() HttpPayloadStructure`

GetPayloadStructure returns the PayloadStructure field if non-nil, zero value otherwise.

### GetPayloadStructureOk

`func (o *SecretProcessesorOutputConfigSettings) GetPayloadStructureOk() (*HttpPayloadStructure, bool)`

GetPayloadStructureOk returns a tuple with the PayloadStructure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayloadStructure

`func (o *SecretProcessesorOutputConfigSettings) SetPayloadStructure(v HttpPayloadStructure)`

SetPayloadStructure sets PayloadStructure field to given value.

### HasPayloadStructure

`func (o *SecretProcessesorOutputConfigSettings) HasPayloadStructure() bool`

HasPayloadStructure returns a boolean if a field has been set.

### GetRateLimit

`func (o *SecretProcessesorOutputConfigSettings) GetRateLimit() int32`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SecretProcessesorOutputConfigSettings) GetRateLimitOk() (*int32, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SecretProcessesorOutputConfigSettings) SetRateLimit(v int32)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SecretProcessesorOutputConfigSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetTlsSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) GetTlsSkipVerify() bool`

GetTlsSkipVerify returns the TlsSkipVerify field if non-nil, zero value otherwise.

### GetTlsSkipVerifyOk

`func (o *SecretProcessesorOutputConfigSettings) GetTlsSkipVerifyOk() (*bool, bool)`

GetTlsSkipVerifyOk returns a tuple with the TlsSkipVerify field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTlsSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) SetTlsSkipVerify(v bool)`

SetTlsSkipVerify sets TlsSkipVerify field to given value.

### HasTlsSkipVerify

`func (o *SecretProcessesorOutputConfigSettings) HasTlsSkipVerify() bool`

HasTlsSkipVerify returns a boolean if a field has been set.

### GetWrapperKey

`func (o *SecretProcessesorOutputConfigSettings) GetWrapperKey() string`

GetWrapperKey returns the WrapperKey field if non-nil, zero value otherwise.

### GetWrapperKeyOk

`func (o *SecretProcessesorOutputConfigSettings) GetWrapperKeyOk() (*string, bool)`

GetWrapperKeyOk returns a tuple with the WrapperKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWrapperKey

`func (o *SecretProcessesorOutputConfigSettings) SetWrapperKey(v string)`

SetWrapperKey sets WrapperKey field to given value.

### HasWrapperKey

`func (o *SecretProcessesorOutputConfigSettings) HasWrapperKey() bool`

HasWrapperKey returns a boolean if a field has been set.

### GetAuth

`func (o *SecretProcessesorOutputConfigSettings) GetAuth() ScannerAuthConfig`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *SecretProcessesorOutputConfigSettings) GetAuthOk() (*ScannerAuthConfig, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *SecretProcessesorOutputConfigSettings) SetAuth(v ScannerAuthConfig)`

SetAuth sets Auth field to given value.


### GetHost

`func (o *SecretProcessesorOutputConfigSettings) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *SecretProcessesorOutputConfigSettings) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *SecretProcessesorOutputConfigSettings) SetHost(v string)`

SetHost sets Host field to given value.


### GetToken

`func (o *SecretProcessesorOutputConfigSettings) GetToken() ModelsSecret`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *SecretProcessesorOutputConfigSettings) GetTokenOk() (*ModelsSecret, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *SecretProcessesorOutputConfigSettings) SetToken(v ModelsSecret)`

SetToken sets Token field to given value.

### HasToken

`func (o *SecretProcessesorOutputConfigSettings) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetTransform

`func (o *SecretProcessesorOutputConfigSettings) GetTransform() string`

GetTransform returns the Transform field if non-nil, zero value otherwise.

### GetTransformOk

`func (o *SecretProcessesorOutputConfigSettings) GetTransformOk() (*string, bool)`

GetTransformOk returns a tuple with the Transform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransform

`func (o *SecretProcessesorOutputConfigSettings) SetTransform(v string)`

SetTransform sets Transform field to given value.

### HasTransform

`func (o *SecretProcessesorOutputConfigSettings) HasTransform() bool`

HasTransform returns a boolean if a field has been set.

### GetEventFormat

`func (o *SecretProcessesorOutputConfigSettings) GetEventFormat() IbmQradarEventFormatConfig`

GetEventFormat returns the EventFormat field if non-nil, zero value otherwise.

### GetEventFormatOk

`func (o *SecretProcessesorOutputConfigSettings) GetEventFormatOk() (*IbmQradarEventFormatConfig, bool)`

GetEventFormatOk returns a tuple with the EventFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventFormat

`func (o *SecretProcessesorOutputConfigSettings) SetEventFormat(v IbmQradarEventFormatConfig)`

SetEventFormat sets EventFormat field to given value.

### HasEventFormat

`func (o *SecretProcessesorOutputConfigSettings) HasEventFormat() bool`

HasEventFormat returns a boolean if a field has been set.

### GetAcks

`func (o *SecretProcessesorOutputConfigSettings) GetAcks() KafkaAcks`

GetAcks returns the Acks field if non-nil, zero value otherwise.

### GetAcksOk

`func (o *SecretProcessesorOutputConfigSettings) GetAcksOk() (*KafkaAcks, bool)`

GetAcksOk returns a tuple with the Acks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcks

`func (o *SecretProcessesorOutputConfigSettings) SetAcks(v KafkaAcks)`

SetAcks sets Acks field to given value.

### HasAcks

`func (o *SecretProcessesorOutputConfigSettings) HasAcks() bool`

HasAcks returns a boolean if a field has been set.

### GetBootstrapServers

`func (o *SecretProcessesorOutputConfigSettings) GetBootstrapServers() string`

GetBootstrapServers returns the BootstrapServers field if non-nil, zero value otherwise.

### GetBootstrapServersOk

`func (o *SecretProcessesorOutputConfigSettings) GetBootstrapServersOk() (*string, bool)`

GetBootstrapServersOk returns a tuple with the BootstrapServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapServers

`func (o *SecretProcessesorOutputConfigSettings) SetBootstrapServers(v string)`

SetBootstrapServers sets BootstrapServers field to given value.

### HasBootstrapServers

`func (o *SecretProcessesorOutputConfigSettings) HasBootstrapServers() bool`

HasBootstrapServers returns a boolean if a field has been set.

### GetCompressionType

`func (o *SecretProcessesorOutputConfigSettings) GetCompressionType() KafkaCompressionType`

GetCompressionType returns the CompressionType field if non-nil, zero value otherwise.

### GetCompressionTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetCompressionTypeOk() (*KafkaCompressionType, bool)`

GetCompressionTypeOk returns a tuple with the CompressionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompressionType

`func (o *SecretProcessesorOutputConfigSettings) SetCompressionType(v KafkaCompressionType)`

SetCompressionType sets CompressionType field to given value.

### HasCompressionType

`func (o *SecretProcessesorOutputConfigSettings) HasCompressionType() bool`

HasCompressionType returns a boolean if a field has been set.

### GetMessageKeyField

`func (o *SecretProcessesorOutputConfigSettings) GetMessageKeyField() string`

GetMessageKeyField returns the MessageKeyField field if non-nil, zero value otherwise.

### GetMessageKeyFieldOk

`func (o *SecretProcessesorOutputConfigSettings) GetMessageKeyFieldOk() (*string, bool)`

GetMessageKeyFieldOk returns a tuple with the MessageKeyField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageKeyField

`func (o *SecretProcessesorOutputConfigSettings) SetMessageKeyField(v string)`

SetMessageKeyField sets MessageKeyField field to given value.

### HasMessageKeyField

`func (o *SecretProcessesorOutputConfigSettings) HasMessageKeyField() bool`

HasMessageKeyField returns a boolean if a field has been set.

### GetPayloadFormat

`func (o *SecretProcessesorOutputConfigSettings) GetPayloadFormat() KafkaPayloadFormat`

GetPayloadFormat returns the PayloadFormat field if non-nil, zero value otherwise.

### GetPayloadFormatOk

`func (o *SecretProcessesorOutputConfigSettings) GetPayloadFormatOk() (*KafkaPayloadFormat, bool)`

GetPayloadFormatOk returns a tuple with the PayloadFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayloadFormat

`func (o *SecretProcessesorOutputConfigSettings) SetPayloadFormat(v KafkaPayloadFormat)`

SetPayloadFormat sets PayloadFormat field to given value.

### HasPayloadFormat

`func (o *SecretProcessesorOutputConfigSettings) HasPayloadFormat() bool`

HasPayloadFormat returns a boolean if a field has been set.

### GetRetries

`func (o *SecretProcessesorOutputConfigSettings) GetRetries() int32`

GetRetries returns the Retries field if non-nil, zero value otherwise.

### GetRetriesOk

`func (o *SecretProcessesorOutputConfigSettings) GetRetriesOk() (*int32, bool)`

GetRetriesOk returns a tuple with the Retries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetries

`func (o *SecretProcessesorOutputConfigSettings) SetRetries(v int32)`

SetRetries sets Retries field to given value.

### HasRetries

`func (o *SecretProcessesorOutputConfigSettings) HasRetries() bool`

HasRetries returns a boolean if a field has been set.

### GetSaslMechanism

`func (o *SecretProcessesorOutputConfigSettings) GetSaslMechanism() KafkaSaslMechanism`

GetSaslMechanism returns the SaslMechanism field if non-nil, zero value otherwise.

### GetSaslMechanismOk

`func (o *SecretProcessesorOutputConfigSettings) GetSaslMechanismOk() (*KafkaSaslMechanism, bool)`

GetSaslMechanismOk returns a tuple with the SaslMechanism field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSaslMechanism

`func (o *SecretProcessesorOutputConfigSettings) SetSaslMechanism(v KafkaSaslMechanism)`

SetSaslMechanism sets SaslMechanism field to given value.

### HasSaslMechanism

`func (o *SecretProcessesorOutputConfigSettings) HasSaslMechanism() bool`

HasSaslMechanism returns a boolean if a field has been set.

### GetSecurityProtocol

`func (o *SecretProcessesorOutputConfigSettings) GetSecurityProtocol() KafkaSecurityProtocol`

GetSecurityProtocol returns the SecurityProtocol field if non-nil, zero value otherwise.

### GetSecurityProtocolOk

`func (o *SecretProcessesorOutputConfigSettings) GetSecurityProtocolOk() (*KafkaSecurityProtocol, bool)`

GetSecurityProtocolOk returns a tuple with the SecurityProtocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityProtocol

`func (o *SecretProcessesorOutputConfigSettings) SetSecurityProtocol(v KafkaSecurityProtocol)`

SetSecurityProtocol sets SecurityProtocol field to given value.

### HasSecurityProtocol

`func (o *SecretProcessesorOutputConfigSettings) HasSecurityProtocol() bool`

HasSecurityProtocol returns a boolean if a field has been set.

### GetTopic

`func (o *SecretProcessesorOutputConfigSettings) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *SecretProcessesorOutputConfigSettings) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *SecretProcessesorOutputConfigSettings) SetTopic(v string)`

SetTopic sets Topic field to given value.

### HasTopic

`func (o *SecretProcessesorOutputConfigSettings) HasTopic() bool`

HasTopic returns a boolean if a field has been set.

### GetKeyField

`func (o *SecretProcessesorOutputConfigSettings) GetKeyField() string`

GetKeyField returns the KeyField field if non-nil, zero value otherwise.

### GetKeyFieldOk

`func (o *SecretProcessesorOutputConfigSettings) GetKeyFieldOk() (*string, bool)`

GetKeyFieldOk returns a tuple with the KeyField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyField

`func (o *SecretProcessesorOutputConfigSettings) SetKeyField(v string)`

SetKeyField sets KeyField field to given value.

### HasKeyField

`func (o *SecretProcessesorOutputConfigSettings) HasKeyField() bool`

HasKeyField returns a boolean if a field has been set.

### GetTtl

`func (o *SecretProcessesorOutputConfigSettings) GetTtl() int32`

GetTtl returns the Ttl field if non-nil, zero value otherwise.

### GetTtlOk

`func (o *SecretProcessesorOutputConfigSettings) GetTtlOk() (*int32, bool)`

GetTtlOk returns a tuple with the Ttl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTtl

`func (o *SecretProcessesorOutputConfigSettings) SetTtl(v int32)`

SetTtl sets Ttl field to given value.

### HasTtl

`func (o *SecretProcessesorOutputConfigSettings) HasTtl() bool`

HasTtl returns a boolean if a field has been set.

### GetValueField

`func (o *SecretProcessesorOutputConfigSettings) GetValueField() string`

GetValueField returns the ValueField field if non-nil, zero value otherwise.

### GetValueFieldOk

`func (o *SecretProcessesorOutputConfigSettings) GetValueFieldOk() (*string, bool)`

GetValueFieldOk returns a tuple with the ValueField field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueField

`func (o *SecretProcessesorOutputConfigSettings) SetValueField(v string)`

SetValueField sets ValueField field to given value.

### HasValueField

`func (o *SecretProcessesorOutputConfigSettings) HasValueField() bool`

HasValueField returns a boolean if a field has been set.

### GetSkipSslVerification

`func (o *SecretProcessesorOutputConfigSettings) GetSkipSslVerification() bool`

GetSkipSslVerification returns the SkipSslVerification field if non-nil, zero value otherwise.

### GetSkipSslVerificationOk

`func (o *SecretProcessesorOutputConfigSettings) GetSkipSslVerificationOk() (*bool, bool)`

GetSkipSslVerificationOk returns a tuple with the SkipSslVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipSslVerification

`func (o *SecretProcessesorOutputConfigSettings) SetSkipSslVerification(v bool)`

SetSkipSslVerification sets SkipSslVerification field to given value.

### HasSkipSslVerification

`func (o *SecretProcessesorOutputConfigSettings) HasSkipSslVerification() bool`

HasSkipSslVerification returns a boolean if a field has been set.

### GetUsePathStyle

`func (o *SecretProcessesorOutputConfigSettings) GetUsePathStyle() bool`

GetUsePathStyle returns the UsePathStyle field if non-nil, zero value otherwise.

### GetUsePathStyleOk

`func (o *SecretProcessesorOutputConfigSettings) GetUsePathStyleOk() (*bool, bool)`

GetUsePathStyleOk returns a tuple with the UsePathStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsePathStyle

`func (o *SecretProcessesorOutputConfigSettings) SetUsePathStyle(v bool)`

SetUsePathStyle sets UsePathStyle field to given value.

### HasUsePathStyle

`func (o *SecretProcessesorOutputConfigSettings) HasUsePathStyle() bool`

HasUsePathStyle returns a boolean if a field has been set.

### GetAuthMode

`func (o *SecretProcessesorOutputConfigSettings) GetAuthMode() string`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *SecretProcessesorOutputConfigSettings) GetAuthModeOk() (*string, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *SecretProcessesorOutputConfigSettings) SetAuthMode(v string)`

SetAuthMode sets AuthMode field to given value.

### HasAuthMode

`func (o *SecretProcessesorOutputConfigSettings) HasAuthMode() bool`

HasAuthMode returns a boolean if a field has been set.

### GetAlertsConfig

`func (o *SecretProcessesorOutputConfigSettings) GetAlertsConfig() PagerdutyAlertsConfig`

GetAlertsConfig returns the AlertsConfig field if non-nil, zero value otherwise.

### GetAlertsConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetAlertsConfigOk() (*PagerdutyAlertsConfig, bool)`

GetAlertsConfigOk returns a tuple with the AlertsConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertsConfig

`func (o *SecretProcessesorOutputConfigSettings) SetAlertsConfig(v PagerdutyAlertsConfig)`

SetAlertsConfig sets AlertsConfig field to given value.

### HasAlertsConfig

`func (o *SecretProcessesorOutputConfigSettings) HasAlertsConfig() bool`

HasAlertsConfig returns a boolean if a field has been set.

### GetDefaultEventType

`func (o *SecretProcessesorOutputConfigSettings) GetDefaultEventType() PagerdutyEventType`

GetDefaultEventType returns the DefaultEventType field if non-nil, zero value otherwise.

### GetDefaultEventTypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetDefaultEventTypeOk() (*PagerdutyEventType, bool)`

GetDefaultEventTypeOk returns a tuple with the DefaultEventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultEventType

`func (o *SecretProcessesorOutputConfigSettings) SetDefaultEventType(v PagerdutyEventType)`

SetDefaultEventType sets DefaultEventType field to given value.

### HasDefaultEventType

`func (o *SecretProcessesorOutputConfigSettings) HasDefaultEventType() bool`

HasDefaultEventType returns a boolean if a field has been set.

### GetSummaryConfig

`func (o *SecretProcessesorOutputConfigSettings) GetSummaryConfig() PagerdutySummaryConfig`

GetSummaryConfig returns the SummaryConfig field if non-nil, zero value otherwise.

### GetSummaryConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetSummaryConfigOk() (*PagerdutySummaryConfig, bool)`

GetSummaryConfigOk returns a tuple with the SummaryConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummaryConfig

`func (o *SecretProcessesorOutputConfigSettings) SetSummaryConfig(v PagerdutySummaryConfig)`

SetSummaryConfig sets SummaryConfig field to given value.

### HasSummaryConfig

`func (o *SecretProcessesorOutputConfigSettings) HasSummaryConfig() bool`

HasSummaryConfig returns a boolean if a field has been set.

### GetHttpIngestUrl

`func (o *SecretProcessesorOutputConfigSettings) GetHttpIngestUrl() string`

GetHttpIngestUrl returns the HttpIngestUrl field if non-nil, zero value otherwise.

### GetHttpIngestUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetHttpIngestUrlOk() (*string, bool)`

GetHttpIngestUrlOk returns a tuple with the HttpIngestUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHttpIngestUrl

`func (o *SecretProcessesorOutputConfigSettings) SetHttpIngestUrl(v string)`

SetHttpIngestUrl sets HttpIngestUrl field to given value.

### HasHttpIngestUrl

`func (o *SecretProcessesorOutputConfigSettings) HasHttpIngestUrl() bool`

HasHttpIngestUrl returns a boolean if a field has been set.

### GetColumnNames

`func (o *SecretProcessesorOutputConfigSettings) GetColumnNames() []string`

GetColumnNames returns the ColumnNames field if non-nil, zero value otherwise.

### GetColumnNamesOk

`func (o *SecretProcessesorOutputConfigSettings) GetColumnNamesOk() (*[]string, bool)`

GetColumnNamesOk returns a tuple with the ColumnNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColumnNames

`func (o *SecretProcessesorOutputConfigSettings) SetColumnNames(v []string)`

SetColumnNames sets ColumnNames field to given value.

### HasColumnNames

`func (o *SecretProcessesorOutputConfigSettings) HasColumnNames() bool`

HasColumnNames returns a boolean if a field has been set.

### GetDatabase

`func (o *SecretProcessesorOutputConfigSettings) GetDatabase() string`

GetDatabase returns the Database field if non-nil, zero value otherwise.

### GetDatabaseOk

`func (o *SecretProcessesorOutputConfigSettings) GetDatabaseOk() (*string, bool)`

GetDatabaseOk returns a tuple with the Database field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabase

`func (o *SecretProcessesorOutputConfigSettings) SetDatabase(v string)`

SetDatabase sets Database field to given value.


### GetUser

`func (o *SecretProcessesorOutputConfigSettings) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *SecretProcessesorOutputConfigSettings) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *SecretProcessesorOutputConfigSettings) SetUser(v string)`

SetUser sets User field to given value.


### GetLabelFields

`func (o *SecretProcessesorOutputConfigSettings) GetLabelFields() []string`

GetLabelFields returns the LabelFields field if non-nil, zero value otherwise.

### GetLabelFieldsOk

`func (o *SecretProcessesorOutputConfigSettings) GetLabelFieldsOk() (*[]string, bool)`

GetLabelFieldsOk returns a tuple with the LabelFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelFields

`func (o *SecretProcessesorOutputConfigSettings) SetLabelFields(v []string)`

SetLabelFields sets LabelFields field to given value.

### HasLabelFields

`func (o *SecretProcessesorOutputConfigSettings) HasLabelFields() bool`

HasLabelFields returns a boolean if a field has been set.

### GetMetricName

`func (o *SecretProcessesorOutputConfigSettings) GetMetricName() PrometheusMetricNameConfig`

GetMetricName returns the MetricName field if non-nil, zero value otherwise.

### GetMetricNameOk

`func (o *SecretProcessesorOutputConfigSettings) GetMetricNameOk() (*PrometheusMetricNameConfig, bool)`

GetMetricNameOk returns a tuple with the MetricName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetricName

`func (o *SecretProcessesorOutputConfigSettings) SetMetricName(v PrometheusMetricNameConfig)`

SetMetricName sets MetricName field to given value.

### HasMetricName

`func (o *SecretProcessesorOutputConfigSettings) HasMetricName() bool`

HasMetricName returns a boolean if a field has been set.

### GetWebhookUrl

`func (o *SecretProcessesorOutputConfigSettings) GetWebhookUrl() ModelsSecret`

GetWebhookUrl returns the WebhookUrl field if non-nil, zero value otherwise.

### GetWebhookUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetWebhookUrlOk() (*ModelsSecret, bool)`

GetWebhookUrlOk returns a tuple with the WebhookUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookUrl

`func (o *SecretProcessesorOutputConfigSettings) SetWebhookUrl(v ModelsSecret)`

SetWebhookUrl sets WebhookUrl field to given value.


### GetBearerToken

`func (o *SecretProcessesorOutputConfigSettings) GetBearerToken() ModelsSecret`

GetBearerToken returns the BearerToken field if non-nil, zero value otherwise.

### GetBearerTokenOk

`func (o *SecretProcessesorOutputConfigSettings) GetBearerTokenOk() (*ModelsSecret, bool)`

GetBearerTokenOk returns a tuple with the BearerToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBearerToken

`func (o *SecretProcessesorOutputConfigSettings) SetBearerToken(v ModelsSecret)`

SetBearerToken sets BearerToken field to given value.

### HasBearerToken

`func (o *SecretProcessesorOutputConfigSettings) HasBearerToken() bool`

HasBearerToken returns a boolean if a field has been set.

### GetWebhookId

`func (o *SecretProcessesorOutputConfigSettings) GetWebhookId() string`

GetWebhookId returns the WebhookId field if non-nil, zero value otherwise.

### GetWebhookIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetWebhookIdOk() (*string, bool)`

GetWebhookIdOk returns a tuple with the WebhookId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookId

`func (o *SecretProcessesorOutputConfigSettings) SetWebhookId(v string)`

SetWebhookId sets WebhookId field to given value.


### GetBucketUrl

`func (o *SecretProcessesorOutputConfigSettings) GetBucketUrl() string`

GetBucketUrl returns the BucketUrl field if non-nil, zero value otherwise.

### GetBucketUrlOk

`func (o *SecretProcessesorOutputConfigSettings) GetBucketUrlOk() (*string, bool)`

GetBucketUrlOk returns a tuple with the BucketUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucketUrl

`func (o *SecretProcessesorOutputConfigSettings) SetBucketUrl(v string)`

SetBucketUrl sets BucketUrl field to given value.

### HasBucketUrl

`func (o *SecretProcessesorOutputConfigSettings) HasBucketUrl() bool`

HasBucketUrl returns a boolean if a field has been set.

### GetParquetFormat

`func (o *SecretProcessesorOutputConfigSettings) GetParquetFormat() ParquetParquetFormatter`

GetParquetFormat returns the ParquetFormat field if non-nil, zero value otherwise.

### GetParquetFormatOk

`func (o *SecretProcessesorOutputConfigSettings) GetParquetFormatOk() (*ParquetParquetFormatter, bool)`

GetParquetFormatOk returns a tuple with the ParquetFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParquetFormat

`func (o *SecretProcessesorOutputConfigSettings) SetParquetFormat(v ParquetParquetFormatter)`

SetParquetFormat sets ParquetFormat field to given value.

### HasParquetFormat

`func (o *SecretProcessesorOutputConfigSettings) HasParquetFormat() bool`

HasParquetFormat returns a boolean if a field has been set.

### GetSourceAccountDetails

`func (o *SecretProcessesorOutputConfigSettings) GetSourceAccountDetails() SecurityLakeSourceAccountDetails`

GetSourceAccountDetails returns the SourceAccountDetails field if non-nil, zero value otherwise.

### GetSourceAccountDetailsOk

`func (o *SecretProcessesorOutputConfigSettings) GetSourceAccountDetailsOk() (*SecurityLakeSourceAccountDetails, bool)`

GetSourceAccountDetailsOk returns a tuple with the SourceAccountDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAccountDetails

`func (o *SecretProcessesorOutputConfigSettings) SetSourceAccountDetails(v SecurityLakeSourceAccountDetails)`

SetSourceAccountDetails sets SourceAccountDetails field to given value.

### HasSourceAccountDetails

`func (o *SecretProcessesorOutputConfigSettings) HasSourceAccountDetails() bool`

HasSourceAccountDetails returns a boolean if a field has been set.

### GetSourceSystem

`func (o *SecretProcessesorOutputConfigSettings) GetSourceSystem() string`

GetSourceSystem returns the SourceSystem field if non-nil, zero value otherwise.

### GetSourceSystemOk

`func (o *SecretProcessesorOutputConfigSettings) GetSourceSystemOk() (*string, bool)`

GetSourceSystemOk returns a tuple with the SourceSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceSystem

`func (o *SecretProcessesorOutputConfigSettings) SetSourceSystem(v string)`

SetSourceSystem sets SourceSystem field to given value.


### GetTenantId

`func (o *SecretProcessesorOutputConfigSettings) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *SecretProcessesorOutputConfigSettings) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.


### GetWorkspaceId

`func (o *SecretProcessesorOutputConfigSettings) GetWorkspaceId() string`

GetWorkspaceId returns the WorkspaceId field if non-nil, zero value otherwise.

### GetWorkspaceIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetWorkspaceIdOk() (*string, bool)`

GetWorkspaceIdOk returns a tuple with the WorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceId

`func (o *SecretProcessesorOutputConfigSettings) SetWorkspaceId(v string)`

SetWorkspaceId sets WorkspaceId field to given value.


### GetDcrConfig

`func (o *SecretProcessesorOutputConfigSettings) GetDcrConfig() Sentinelv2DCRConfig`

GetDcrConfig returns the DcrConfig field if non-nil, zero value otherwise.

### GetDcrConfigOk

`func (o *SecretProcessesorOutputConfigSettings) GetDcrConfigOk() (*Sentinelv2DCRConfig, bool)`

GetDcrConfigOk returns a tuple with the DcrConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDcrConfig

`func (o *SecretProcessesorOutputConfigSettings) SetDcrConfig(v Sentinelv2DCRConfig)`

SetDcrConfig sets DcrConfig field to given value.

### HasDcrConfig

`func (o *SecretProcessesorOutputConfigSettings) HasDcrConfig() bool`

HasDcrConfig returns a boolean if a field has been set.

### GetRuleId

`func (o *SecretProcessesorOutputConfigSettings) GetRuleId() string`

GetRuleId returns the RuleId field if non-nil, zero value otherwise.

### GetRuleIdOk

`func (o *SecretProcessesorOutputConfigSettings) GetRuleIdOk() (*string, bool)`

GetRuleIdOk returns a tuple with the RuleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleId

`func (o *SecretProcessesorOutputConfigSettings) SetRuleId(v string)`

SetRuleId sets RuleId field to given value.

### HasRuleId

`func (o *SecretProcessesorOutputConfigSettings) HasRuleId() bool`

HasRuleId returns a boolean if a field has been set.

### GetStreamName

`func (o *SecretProcessesorOutputConfigSettings) GetStreamName() string`

GetStreamName returns the StreamName field if non-nil, zero value otherwise.

### GetStreamNameOk

`func (o *SecretProcessesorOutputConfigSettings) GetStreamNameOk() (*string, bool)`

GetStreamNameOk returns a tuple with the StreamName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStreamName

`func (o *SecretProcessesorOutputConfigSettings) SetStreamName(v string)`

SetStreamName sets StreamName field to given value.


### GetMessageTemplate

`func (o *SecretProcessesorOutputConfigSettings) GetMessageTemplate() string`

GetMessageTemplate returns the MessageTemplate field if non-nil, zero value otherwise.

### GetMessageTemplateOk

`func (o *SecretProcessesorOutputConfigSettings) GetMessageTemplateOk() (*string, bool)`

GetMessageTemplateOk returns a tuple with the MessageTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageTemplate

`func (o *SecretProcessesorOutputConfigSettings) SetMessageTemplate(v string)`

SetMessageTemplate sets MessageTemplate field to given value.

### HasMessageTemplate

`func (o *SecretProcessesorOutputConfigSettings) HasMessageTemplate() bool`

HasMessageTemplate returns a boolean if a field has been set.

### GetAccount

`func (o *SecretProcessesorOutputConfigSettings) GetAccount() string`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *SecretProcessesorOutputConfigSettings) GetAccountOk() (*string, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *SecretProcessesorOutputConfigSettings) SetAccount(v string)`

SetAccount sets Account field to given value.


### GetCaseInsensitivity

`func (o *SecretProcessesorOutputConfigSettings) GetCaseInsensitivity() bool`

GetCaseInsensitivity returns the CaseInsensitivity field if non-nil, zero value otherwise.

### GetCaseInsensitivityOk

`func (o *SecretProcessesorOutputConfigSettings) GetCaseInsensitivityOk() (*bool, bool)`

GetCaseInsensitivityOk returns a tuple with the CaseInsensitivity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaseInsensitivity

`func (o *SecretProcessesorOutputConfigSettings) SetCaseInsensitivity(v bool)`

SetCaseInsensitivity sets CaseInsensitivity field to given value.

### HasCaseInsensitivity

`func (o *SecretProcessesorOutputConfigSettings) HasCaseInsensitivity() bool`

HasCaseInsensitivity returns a boolean if a field has been set.

### GetRole

`func (o *SecretProcessesorOutputConfigSettings) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *SecretProcessesorOutputConfigSettings) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *SecretProcessesorOutputConfigSettings) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *SecretProcessesorOutputConfigSettings) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetStage

`func (o *SecretProcessesorOutputConfigSettings) GetStage() string`

GetStage returns the Stage field if non-nil, zero value otherwise.

### GetStageOk

`func (o *SecretProcessesorOutputConfigSettings) GetStageOk() (*string, bool)`

GetStageOk returns a tuple with the Stage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStage

`func (o *SecretProcessesorOutputConfigSettings) SetStage(v string)`

SetStage sets Stage field to given value.

### HasStage

`func (o *SecretProcessesorOutputConfigSettings) HasStage() bool`

HasStage returns a boolean if a field has been set.

### GetWarehouse

`func (o *SecretProcessesorOutputConfigSettings) GetWarehouse() string`

GetWarehouse returns the Warehouse field if non-nil, zero value otherwise.

### GetWarehouseOk

`func (o *SecretProcessesorOutputConfigSettings) GetWarehouseOk() (*string, bool)`

GetWarehouseOk returns a tuple with the Warehouse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouse

`func (o *SecretProcessesorOutputConfigSettings) SetWarehouse(v string)`

SetWarehouse sets Warehouse field to given value.

### HasWarehouse

`func (o *SecretProcessesorOutputConfigSettings) HasWarehouse() bool`

HasWarehouse returns a boolean if a field has been set.

### GetChannelPrefix

`func (o *SecretProcessesorOutputConfigSettings) GetChannelPrefix() string`

GetChannelPrefix returns the ChannelPrefix field if non-nil, zero value otherwise.

### GetChannelPrefixOk

`func (o *SecretProcessesorOutputConfigSettings) GetChannelPrefixOk() (*string, bool)`

GetChannelPrefixOk returns a tuple with the ChannelPrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelPrefix

`func (o *SecretProcessesorOutputConfigSettings) SetChannelPrefix(v string)`

SetChannelPrefix sets ChannelPrefix field to given value.

### HasChannelPrefix

`func (o *SecretProcessesorOutputConfigSettings) HasChannelPrefix() bool`

HasChannelPrefix returns a boolean if a field has been set.

### GetPipe

`func (o *SecretProcessesorOutputConfigSettings) GetPipe() string`

GetPipe returns the Pipe field if non-nil, zero value otherwise.

### GetPipeOk

`func (o *SecretProcessesorOutputConfigSettings) GetPipeOk() (*string, bool)`

GetPipeOk returns a tuple with the Pipe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPipe

`func (o *SecretProcessesorOutputConfigSettings) SetPipe(v string)`

SetPipe sets Pipe field to given value.


### GetPrivateKey

`func (o *SecretProcessesorOutputConfigSettings) GetPrivateKey() ModelsSecret`

GetPrivateKey returns the PrivateKey field if non-nil, zero value otherwise.

### GetPrivateKeyOk

`func (o *SecretProcessesorOutputConfigSettings) GetPrivateKeyOk() (*ModelsSecret, bool)`

GetPrivateKeyOk returns a tuple with the PrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKey

`func (o *SecretProcessesorOutputConfigSettings) SetPrivateKey(v ModelsSecret)`

SetPrivateKey sets PrivateKey field to given value.


### GetAllowInsecure

`func (o *SecretProcessesorOutputConfigSettings) GetAllowInsecure() bool`

GetAllowInsecure returns the AllowInsecure field if non-nil, zero value otherwise.

### GetAllowInsecureOk

`func (o *SecretProcessesorOutputConfigSettings) GetAllowInsecureOk() (*bool, bool)`

GetAllowInsecureOk returns a tuple with the AllowInsecure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowInsecure

`func (o *SecretProcessesorOutputConfigSettings) SetAllowInsecure(v bool)`

SetAllowInsecure sets AllowInsecure field to given value.

### HasAllowInsecure

`func (o *SecretProcessesorOutputConfigSettings) HasAllowInsecure() bool`

HasAllowInsecure returns a boolean if a field has been set.

### GetMaxRecordSizeMb

`func (o *SecretProcessesorOutputConfigSettings) GetMaxRecordSizeMb() int32`

GetMaxRecordSizeMb returns the MaxRecordSizeMb field if non-nil, zero value otherwise.

### GetMaxRecordSizeMbOk

`func (o *SecretProcessesorOutputConfigSettings) GetMaxRecordSizeMbOk() (*int32, bool)`

GetMaxRecordSizeMbOk returns a tuple with the MaxRecordSizeMb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRecordSizeMb

`func (o *SecretProcessesorOutputConfigSettings) SetMaxRecordSizeMb(v int32)`

SetMaxRecordSizeMb sets MaxRecordSizeMb field to given value.

### HasMaxRecordSizeMb

`func (o *SecretProcessesorOutputConfigSettings) HasMaxRecordSizeMb() bool`

HasMaxRecordSizeMb returns a boolean if a field has been set.

### GetSource

`func (o *SecretProcessesorOutputConfigSettings) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *SecretProcessesorOutputConfigSettings) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *SecretProcessesorOutputConfigSettings) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *SecretProcessesorOutputConfigSettings) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetSourcetype

`func (o *SecretProcessesorOutputConfigSettings) GetSourcetype() string`

GetSourcetype returns the Sourcetype field if non-nil, zero value otherwise.

### GetSourcetypeOk

`func (o *SecretProcessesorOutputConfigSettings) GetSourcetypeOk() (*string, bool)`

GetSourcetypeOk returns a tuple with the Sourcetype field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcetype

`func (o *SecretProcessesorOutputConfigSettings) SetSourcetype(v string)`

SetSourcetype sets Sourcetype field to given value.

### HasSourcetype

`func (o *SecretProcessesorOutputConfigSettings) HasSourcetype() bool`

HasSourcetype returns a boolean if a field has been set.

### GetToCreate

`func (o *SecretProcessesorOutputConfigSettings) GetToCreate() bool`

GetToCreate returns the ToCreate field if non-nil, zero value otherwise.

### GetToCreateOk

`func (o *SecretProcessesorOutputConfigSettings) GetToCreateOk() (*bool, bool)`

GetToCreateOk returns a tuple with the ToCreate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToCreate

`func (o *SecretProcessesorOutputConfigSettings) SetToCreate(v bool)`

SetToCreate sets ToCreate field to given value.

### HasToCreate

`func (o *SecretProcessesorOutputConfigSettings) HasToCreate() bool`

HasToCreate returns a boolean if a field has been set.

### GetSourceMetadata

`func (o *SecretProcessesorOutputConfigSettings) GetSourceMetadata() SumologicSourceMetadata`

GetSourceMetadata returns the SourceMetadata field if non-nil, zero value otherwise.

### GetSourceMetadataOk

`func (o *SecretProcessesorOutputConfigSettings) GetSourceMetadataOk() (*SumologicSourceMetadata, bool)`

GetSourceMetadataOk returns a tuple with the SourceMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceMetadata

`func (o *SecretProcessesorOutputConfigSettings) SetSourceMetadata(v SumologicSourceMetadata)`

SetSourceMetadata sets SourceMetadata field to given value.

### HasSourceMetadata

`func (o *SecretProcessesorOutputConfigSettings) HasSourceMetadata() bool`

HasSourceMetadata returns a boolean if a field has been set.

### GetApiKey

`func (o *SecretProcessesorOutputConfigSettings) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *SecretProcessesorOutputConfigSettings) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *SecretProcessesorOutputConfigSettings) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *SecretProcessesorOutputConfigSettings) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### GetEnableCompression

`func (o *SecretProcessesorOutputConfigSettings) GetEnableCompression() bool`

GetEnableCompression returns the EnableCompression field if non-nil, zero value otherwise.

### GetEnableCompressionOk

`func (o *SecretProcessesorOutputConfigSettings) GetEnableCompressionOk() (*bool, bool)`

GetEnableCompressionOk returns a tuple with the EnableCompression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableCompression

`func (o *SecretProcessesorOutputConfigSettings) SetEnableCompression(v bool)`

SetEnableCompression sets EnableCompression field to given value.

### HasEnableCompression

`func (o *SecretProcessesorOutputConfigSettings) HasEnableCompression() bool`

HasEnableCompression returns a boolean if a field has been set.

### GetTenantFqdn

`func (o *SecretProcessesorOutputConfigSettings) GetTenantFqdn() string`

GetTenantFqdn returns the TenantFqdn field if non-nil, zero value otherwise.

### GetTenantFqdnOk

`func (o *SecretProcessesorOutputConfigSettings) GetTenantFqdnOk() (*string, bool)`

GetTenantFqdnOk returns a tuple with the TenantFqdn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantFqdn

`func (o *SecretProcessesorOutputConfigSettings) SetTenantFqdn(v string)`

SetTenantFqdn sets TenantFqdn field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


