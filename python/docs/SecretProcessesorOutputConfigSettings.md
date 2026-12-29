# SecretProcessesorOutputConfigSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_url** | **str** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**batch_config** | [**BatchConfigBatchConfig**](BatchConfigBatchConfig.md) |  | 
**compression** | **str** | Compression applied before upload. Scanner indexes both uncompressed and gzip objects. | 
**container** | **str** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**format_config** | [**FormatterFormatConfig**](FormatterFormatConfig.md) |  | [optional] 
**partition_format** | **str** | Directory structure used to partition stored objects. | [optional] 
**prefix** | **str** | Optional prefix for S3 object keys. Should match the prefix on the Scanner source. | [optional] 
**message_group_id** | **str** | The message group ID for FIFO queues. This is required for FIFO queues. | [optional] 
**queue_type** | [**AwssqsoutputQueueType**](AwssqsoutputQueueType.md) |  | [optional] 
**queue_url** | **str** | The URL of the SQS queue to poll for messages. | [optional] 
**region** | **str** | The AWS region where the S3 bucket is located. | 
**role_arn** | **str** | The Amazon Resource Name (ARN) of the IAM role to assume which grants access to the S3 bucket | [optional] 
**dataset** | **str** | The name of the BigQuery dataset where the table resides | [optional] 
**bucket** | **str** | The S3 bucket in your AWS account that Scanner indexes. | 
**project_id** | **str** |  | 
**table** | **str** | The name of the table in Snowflake where the data will be written. If the table doesn&#39;t exist, the connector will create it. | 
**application_name** | **str** | ApplicationName is stamped on every record. Coralogix uses this to separate environments/tenants. | 
**communication** | [**IbmQradarCommunicationConfig**](IbmQradarCommunicationConfig.md) |  | [optional] 
**subsystem_name** | **str** | SubsystemName is stamped on every record. Coralogix uses this to separate components within an application. | 
**timestamp_record_location** | **str** | TimestampRecordLocation is an optional JSONPath (&#x60;$.event.time&#x60;) or gjson path pointing at the timestamp field inside each incoming record. When unset the connector stamps the current time on every record; when set the connector reads the field, and sends a record whose value is missing or can&#39;t be used without a timestamp. | [optional] 
**ingress_address** | **str** | Your group&#39;s ingress address found in your group information panel. This is the hostname where your Cribl instance is accessible. | [optional] 
**path** | **str** | The path you&#39;ve set for your HTTP Source&#39;s HTTP Event API. This is the endpoint path where data will be sent. Note: You do not need to append &#x60;_bulk&#x60; to this path as the connector already does this for you. | [optional] 
**port** | **str** | The port of the Splunk instance. | 
**catalog** | **str** | The Unity Catalog name | 
**var_schema** | **str** | The schema within the database that contains the target pipe. | 
**server_hostname** | **str** | The Databricks workspace hostname (e.g. adb-1234567890.azuredatabricks.net) | 
**write_mode** | [**DatabricksLakehouseWriteMode**](DatabricksLakehouseWriteMode.md) |  | 
**client_id** | **str** | The application (client) ID registered in Microsoft Entra. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ddsource** | **str** | The integration name associated with your log: the technology from which the log originated. When it matches an integration name, Datadog automatically installs the corresponding parsers and facets. | [optional] 
**ddtags** | **List[str]** | Tags associated with your logs. | [optional] 
**domain_url** | **str** | The base domain of the Datadog API (e.g., us5.datadoghq.com). Logs are sent to https://http-intake.logs.&lt;DOMAIN_URL&gt;/api/v2/logs | [optional] 
**hostname** | **str** | The name of the originating host of the log. | [optional] 
**service** | **str** | The name of the application or service generating the log events. It is used to switch from Logs to APM, so make sure you define the same value when you use both products. | [optional] 
**timestamp_field** | **str** | Optional JSON path to the event timestamp in each record, sent as the event&#39;s time. Records where it is missing, unparseable or out of range are sent without a time, so Splunk uses the time it received them. | [optional] 
**auth_config** | [**SlackAuthConfig**](SlackAuthConfig.md) |  | [optional] 
**auth_type** | **str** |  | [optional] 
**cloud_id** | **str** |  | [optional] 
**connection_config** | [**ElasticsearchConnectionConfig**](ElasticsearchConnectionConfig.md) |  | [optional] 
**connection_type** | **str** |  | [optional] 
**index** | **str** | The name of the index to write to. | 
**insecure_skip_verify** | **bool** | Whether to skip TLS certificate verification (not recommended for production). | [optional] 
**url** | **str** | The URL of the Wazuh indexer API (must start with https). | 
**username** | **str** | The username for authenticating with the Wazuh indexer. | 
**format** | [**ScannerFormatConfig**](ScannerFormatConfig.md) |  | [optional] 
**collection_time_path** | **str** |  | 
**compress** | **bool** |  | [optional] 
**credentials_json** | [**ModelsSecret**](ModelsSecret.md) |  | 
**endpoint** | **str** | Base URL of the Tsuga cluster&#39;s intake, e.g. https://intake.&lt;cluster&gt;.tsuga.com | 
**environment_namespace** | **str** |  | [optional] 
**forwarder** | **str** |  | [optional] 
**instance_id** | **str** |  | 
**log_entry_time_path** | **str** |  | 
**log_type** | **str** |  | 
**headers** | [**List[KafkaKafkaHeader]**](KafkaKafkaHeader.md) | Static headers to add to each Kafka message | [optional] 
**max_batch_data_size** | **int** | The maximum size in KB of each request body. This does not affect the single payload structure. | [optional] 
**max_batch_record_count** | **int** | The maximum number of records to include in a single batch. For single payload structure, this is automatically set to 1. For other payload structures, this determines the maximum number of records sent in a single request. | [optional] 
**method** | **str** | The HTTP method to use for requests (GET, POST, PUT, PATCH, or DELETE). | [optional] 
**payload_structure** | [**HttpPayloadStructure**](HttpPayloadStructure.md) |  | [optional] 
**rate_limit** | **int** | Maximum number of requests per second to send to the endpoint. | [optional] 
**tls_skip_verify** | **bool** |  | [optional] 
**wrapper_key** | **str** | The key to use for wrapping the payload when PayloadStructure is set to &#39;wrapped&#39;. | [optional] 
**auth** | [**ScannerAuthConfig**](ScannerAuthConfig.md) |  | 
**host** | **str** | The host set on every event, used as-is. If left empty, the token&#39;s default host applies. | 
**token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**transform** | **str** | Optional transform schema Hydrolix should apply when handling payloads. Sent as the &#x60;X-Hdx-Transform&#x60; header. | [optional] 
**event_format** | [**IbmQradarEventFormatConfig**](IbmQradarEventFormatConfig.md) |  | [optional] 
**acks** | [**KafkaAcks**](KafkaAcks.md) |  | [optional] 
**bootstrap_servers** | **str** | Comma-separated list of Kafka broker addresses (host:port) | [optional] 
**compression_type** | [**KafkaCompressionType**](KafkaCompressionType.md) |  | [optional] 
**message_key_field** | **str** | JSON field path to extract as the Kafka message key (uses gjson syntax) | [optional] 
**payload_format** | [**KafkaPayloadFormat**](KafkaPayloadFormat.md) |  | [optional] 
**retries** | **int** | Number of retry attempts for failed writes | [optional] 
**sasl_mechanism** | [**KafkaSaslMechanism**](KafkaSaslMechanism.md) |  | [optional] 
**security_protocol** | [**KafkaSecurityProtocol**](KafkaSecurityProtocol.md) |  | [optional] 
**topic** | **str** | The Kafka topic to publish messages to | [optional] 
**key_field** | **str** | The field in the incoming record to use as the key | [optional] 
**ttl** | **int** | Time-to-live in seconds for stored key-value pairs, between 5 seconds and 48 hours | [optional] 
**value_field** | **str** |  | [optional] 
**skip_ssl_verification** | **bool** | Whether to skip SSL certificate verification (useful for self-signed certificates or development environments) | [optional] 
**use_path_style** | **bool** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. | [optional] 
**auth_mode** | **str** | Not exposed in the config meta; present only to reject AWS role auth submitted via the API. | [optional] 
**alerts_config** | [**PagerdutyAlertsConfig**](PagerdutyAlertsConfig.md) |  | [optional] 
**default_event_type** | [**PagerdutyEventType**](PagerdutyEventType.md) |  | [optional] 
**summary_config** | [**PagerdutySummaryConfig**](PagerdutySummaryConfig.md) |  | [optional] 
**http_ingest_url** | **str** |  | [optional] 
**column_names** | **List[str]** | The column names to write data to, must match the root fields of the data If not provided all root fields will be used | [optional] 
**database** | **str** | The Snowflake database that contains the target pipe. | 
**user** | **str** | The username of the Snowflake account used to authenticate. The user&#39;s DEFAULT_ROLE must be set to a role with access to the pipe. | 
**label_fields** | **List[str]** |  | [optional] 
**metric_name** | [**PrometheusMetricNameConfig**](PrometheusMetricNameConfig.md) |  | [optional] 
**webhook_url** | [**ModelsSecret**](ModelsSecret.md) |  | 
**bearer_token** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**webhook_id** | **str** | The RunReveal webhook ID. Only the ID — not the full URL shown in the RunReveal UI. | 
**bucket_url** | **str** | The name of the S3 bucket where data will be stored | [optional] 
**parquet_format** | [**ParquetParquetFormatter**](ParquetParquetFormatter.md) |  | [optional] 
**source_account_details** | [**SecurityLakeSourceAccountDetails**](SecurityLakeSourceAccountDetails.md) |  | [optional] 
**source_system** | **str** | Free-form label identifying the source system in Sentinel. Must NOT be \&quot;Microsoft Sentinel\&quot; — that value is restricted by the API. | 
**tenant_id** | **str** | The Microsoft Entra tenant (directory) ID. | 
**workspace_id** | **str** | The Log Analytics workspace ID (GUID) that will store the STIX objects. | 
**dcr_config** | [**Sentinelv2DCRConfig**](Sentinelv2DCRConfig.md) |  | [optional] 
**rule_id** | **str** | Deprecated: RuleID is the legacy v1 top-level rule id. It is retained so a v1-shaped config still works against the v2 connector; when set with no DCRConfig it is treated as manual mode against this rule id. | [optional] 
**stream_name** | **str** | The name of the data stream defined in the Data Collection Rule. | 
**message_template** | **str** |  | [optional] 
**account** | **str** | The unique identifier for your Snowflake account, e.g. &#39;orgname-account_name&#39;. | 
**case_insensitivity** | **bool** | Treat column names as case-insensitive (convert to uppercase) to match Snowflake&#39;s default behavior. | [optional] 
**role** | **str** | The name of the Role your service account was granted which can access your resources. | [optional] 
**stage** | **str** | The name of the Snowflake stage where the data will be copied to. The connector creates or replaces the stage. | [optional] 
**warehouse** | **str** | The Snowflake virtual warehouse to use for executing queries and processing data. | [optional] 
**channel_prefix** | **str** | Optional prefix for the channel name. Channels are named \&quot;{prefix}_{instanceID}_{i}\&quot; where instanceID is a fresh random ID per connector instance. | [optional] 
**pipe** | **str** | The name of the pre-existing STREAMING pipe (created with DATA_SOURCE(TYPE &#x3D;&gt; &#39;STREAMING&#39;)), or the table&#39;s default pipe \&quot;&lt;TABLE&gt;-STREAMING\&quot;. | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**allow_insecure** | **bool** | Skip TLS verification. Not recommended outside local testing. | [optional] 
**max_record_size_mb** | **int** | The largest record sent, in MB (1 to 8). A larger record fails and isn&#39;t sent. If left empty, 4. | [optional] 
**source** | **str** | The source set on every event, used as-is. If left empty, the token&#39;s default source applies. | [optional] 
**sourcetype** | **str** | The sourcetype set on every event, used as-is. If left empty, the token&#39;s default sourcetype applies. | [optional] 
**to_create** | **bool** | Ensure this is selected if you want the connector to create the index for you. If you are using a pre-existing index, please leave this deselected. Read our docs for more context on Splunk token &amp; Index scoping. | [optional] 
**source_metadata** | [**SumologicSourceMetadata**](SumologicSourceMetadata.md) |  | [optional] 
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**enable_compression** | **bool** | By default the connector gzips the request body and sends &#x60;Content-Encoding: gzip&#x60;. Set true to send uncompressed instead. This MUST match the HTTP Log Collector&#39;s Compression setting in the XSIAM UI. | [optional] 
**tenant_fqdn** | **str** | The XSIAM tenant API FQDN, hostname only (no scheme, no path). | 

## Example

```python
from monad.models.secret_processesor_output_config_settings import SecretProcessesorOutputConfigSettings

# TODO update the JSON string below
json = "{}"
# create an instance of SecretProcessesorOutputConfigSettings from a JSON string
secret_processesor_output_config_settings_instance = SecretProcessesorOutputConfigSettings.from_json(json)
# print the JSON string representation of the object
print(SecretProcessesorOutputConfigSettings.to_json())

# convert the object into a dict
secret_processesor_output_config_settings_dict = secret_processesor_output_config_settings_instance.to_dict()
# create an instance of SecretProcessesorOutputConfigSettings from a dict
secret_processesor_output_config_settings_from_dict = SecretProcessesorOutputConfigSettings.from_dict(secret_processesor_output_config_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


