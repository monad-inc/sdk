# SecretProcessesorInputConfigSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, data from 6 months ago up till now from zoom is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**base_url** | **str** | The base URL of your Workato instance. This varies by region (e.g., https://www.workato.com for US, https://app.eu.workato.com for EU, https://app.sg.workato.com for Singapore). | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**action_filter** | **str** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. | [optional] 
**client_id** | **str** | OAuth2 Client ID for authenticating with the Workiva API | 
**cloud_id** | **str** | This is your cloudID in atlassian.  To get it visit https://&lt;domain&gt;.atlassian.net/_edge/tenant_info | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**repository_id** | **str** | RepositoryID is an optional Aikido repository ID to scope results. | [optional] 
**search** | **str** | Free-text search term to filter activity log entries. | [optional] 
**user_type_filter** | **str** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. | [optional] 
**cron** | **str** | Cron expression to schedule the data collection. | 
**filter_code_repo_id** | **str** | Filter issues to only those belonging to a given code repo. | [optional] 
**filter_container_repo_id** | **str** | Filter issues to only those belonging to a given container repo. | [optional] 
**filter_issue_type** | **str** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. | [optional] 
**filter_language** | **str** | Filter issues by programming language, e.g. JS, GO, PY. | [optional] 
**filter_severity** | **str** | Filter issues by severity. Allowed values: critical, high, medium, low. | [optional] 
**filter_status** | **str** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. | [optional] 
**project** | **str** | The GCP project ID containing the BigQuery dataset | 
**service** | **str** | Service to query events for. | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cluster_resource_id** | **str** |  | [optional] 
**log_category** | **str** |  | 
**source** | [**SnowflakeAuthenticationLogsSource**](SnowflakeAuthenticationLogsSource.md) |  | 
**tenant_id** | **str** | The Azure Entra ID tenant (directory) ID. | 
**types** | **List[str]** | Types restricts which indicator types are emitted; empty emits all types. | [optional] 
**auth** | [**ZendeskAuditLogsAuthConfig**](ZendeskAuditLogsAuthConfig.md) |  | 
**auth_url** | **str** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. | [optional] 
**event_type** | **str** | Only includes events of a specific event type: https://www.twilio.com/docs/usage/monitor-events#event-types | [optional] 
**organization_ids** | **List[str]** | List of Anthropic organization IDs to fetch projects for. If not specified, projects for all organizations accessible by the provided access key will be fetched. | [optional] 
**interval_seconds** | **int** | Time interval in seconds between consecutive GraphQL API calls | [optional] 
**audit_log_level** | [**ArmorcodeAuditLogsAuditLogLevel**](ArmorcodeAuditLogsAuditLogLevel.md) |  | 
**email** | **str** | Email address to use to authenticate with Google Cloud (required for service_account auth). | 
**audience** | **str** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ | 
**auth_type** | **str** | Authentication type (service_account or oauth) | 
**host** | **str** | The API hostname for your Duo Security integration. | 
**auth_config** | [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**region** | **str** | Region selects the Veracode API endpoint. Must be \&quot;US\&quot; or \&quot;EU\&quot;. | 
**resource_types** | **List[str]** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). | 
**role_arn** | **str** | The ARN of the IAM role to assume for accessing the SQS queue. | [optional] 
**severity** | **str** | Optional filter: only collect detections of this severity. The API accepts one severity per request. | [optional] 
**accounts** | [**List[AwsIamAliasesAccount]**](AwsIamAliasesAccount.md) | List of AWS accounts to fetch IAM aliases from | [optional] 
**child_type** | [**TypesChildType**](TypesChildType.md) |  | [optional] 
**parent_id** | **str** | Parent ID to list children for | [optional] 
**bucket** | **str** | Name of the S3 bucket that receives Redshift audit logs. | 
**compression** | **str** | Compression format of the objects | 
**format** | **str** | File format of the objects | 
**key_filter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**partition_format** | **str** | Partition format of your bucket. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), or simple date (&#39;2024/01/01&#39;). | 
**prefix** | **str** | Prefix of the audit log keys, up to (but not including) the date partition — e.g. \&quot;AWSLogs/123456789012/redshift/us-east-1\&quot;. If you configured a custom S3 key prefix for audit logging, include it here. | [optional] 
**record_location** | **str** | JSONPath location of the records array in the GraphQL response | [optional] 
**var_schema** | **str** | The schema within the Snowflake database where the target table resides. | 
**disable_body_inlining** | **bool** | Off by default so a zero value inlines bodies. | [optional] 
**max_inline_body_bytes** | **int** | 0 means defaultMaxInlineBodyBytes. | [optional] 
**queue_url** | **str** | The URL of the SQS queue to poll for messages. | 
**use_fips** | **bool** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). | [optional] 
**uses_sns** | **bool** |  | [optional] 
**with_metadata** | **bool** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. | [optional] 
**chunking_mode** | [**AwsSqsS3CloudtrailChunkingMode**](AwsSqsS3CloudtrailChunkingMode.md) |  | [optional] 
**exclude_digest_files** | **bool** | ExcludeDigestFiles skips keys containing \&quot;/CloudTrail-Digest/\&quot; (hash signatures, not events). | [optional] 
**correlation_id** | **str** | The correlation ID of the log | [optional] 
**resource_group_name** | **str** | The name of the resource group containing the virtual network | [optional] 
**resource_provider** | **str** | The provider of the resource | [optional] 
**resource_uri** | **str** | The URI of the resource | [optional] 
**subscription_id** | **str** | The Pub/Sub subscription name to pull messages from. | [optional] 
**account_url** | **str** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**container** | **str** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**partition_format_template** | **str** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. | [optional] 
**consumer_group** | **str** |  | 
**event_hub_name** | **str** | The name of the specific Event Hub to consume from | [optional] 
**event_hub_namespace** | **str** | The fully qualified namespace URL (e.g., &#x60;your-namespace.servicebus.windows.net&#x60;) | [optional] 
**lookback_duration** | **str** | Initial lookback duration for first sync (e.g., \&quot;24h\&quot;, \&quot;168h\&quot;). Respects API retention limits. | [optional] 
**storage_account_url** | **str** | The Azure storage account URL where flow logs are stored | [optional] 
**virtual_network_name** | **str** | The name of the virtual network for which flow logs are being collected | [optional] 
**ingestion_lag_seconds** | **int** |  | [optional] 
**log_group_name** | **str** |  | [optional] 
**dataset** | **str** | The BigQuery dataset ID containing the table | [optional] 
**query** | **str** | Optional custom query to use instead of table (must include timestamp_column) | 
**table** | **str** | The name of the table in Snowflake to query data from. | [optional] 
**timestamp_column** | **str** | The column containing timestamp values used for incremental loading | 
**import_historical_data** | **bool** | On the first sync, also import up to 14 days of historical events (Box&#39;s streaming retention limit). Off by default, and existing pipelines running are not affected. For older data, use Box Reports: https://docs.box.com/en/box-admin-tools/reporting-and-insights/using-reports. | [optional] 
**filter_term** | **str** | Limits the results to only users whose name or login start with the search term. | [optional] 
**organization_id** | **str** | The Workiva organization ID to fetch activity logs from | 
**hostname** | **str** | The Brinqa environment hostname (e.g., \&quot;ssb.brinqa.net\&quot;) | [optional] 
**org_slug** | **str** | The ID or slug of the organization | 
**enable_pagination** | **bool** | Enable pagination support | [optional] 
**graphql_query** | **str** | The GraphQL query to execute against the endpoint to fetch data | [optional] 
**has_next_page_path** | **str** | JSONPath location to check if there are more pages | [optional] 
**pagination_cursor_path** | **str** | JSONPath location for pagination cursor/token | [optional] 
**variables** | [**List[MonadGraphqlInputVariable]**](MonadGraphqlInputVariable.md) | GraphQL query variables to pass with each request | [optional] 
**account_id** | **str** | Account ID for the input | 
**asset_types** | [**List[WizAssetType]**](WizAssetType.md) | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. | 
**resource_names** | **List[str]** | The resources to query logs from. | [optional] 
**endpoint_url** | **str** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. | 
**result** | [**List[WizResult]**](WizResult.md) | Result types for Wiz. Ex: &#39;PASSED&#39;, &#39;FAILED&#39;, &#39;ERROR&#39;, &#39;NOT ASSESSED&#39;. | [optional] 
**status** | [**List[WizStatus]**](WizStatus.md) | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. | [optional] 
**enable_proto_payload_parsing** | **bool** | Enables automatic parsing of embedded protocol buffer payloads within the input. | [optional] 
**filter** | [**CognitoUsersFilter**](CognitoUsersFilter.md) |  | [optional] 
**cloud_platform** | [**List[WizCloudPlatform]**](WizCloudPlatform.md) | Cloud Platform types for Wiz. Ex: &#39;AWS&#39;, &#39;AZURE&#39;, &#39;GCP&#39;. | [optional] 
**entity_type** | [**List[WizEntityType]**](WizEntityType.md) | Entity types for Wiz. | 
**full_snapshot** | **bool** | Re-fetch every resource of the selected entity types on each sync instead of only resources updated since the last sync. | [optional] 
**interval** | **int** | How often to check for new alerts in seconds | [optional] 
**identity_providers** | **List[str]** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. | [optional] 
**zone_ids** | **List[str]** | List of zone IDs (for zone-level rulesets). If empty and AccountID is not specified, fetches from all zones. | [optional] 
**include_bot_fields** | **bool** | Include Bot Management fields (requires Enterprise plan with Bot Management add-on) | [optional] 
**zone_id** | **str** | Cloudflare Zone ID | [optional] 
**fields** | **List[str]** | Fields to include in the query. Leave empty to use default curated list. Only fields available to your account will be included (validated against API). Maximum 50 fields due to API constraints. | [optional] 
**exclude_cdn_cgi** | **bool** | Exclude connections to Cloudflare /cdn-cgi paths. Default: true | [optional] 
**exclude_issue_type** | **List[str]** | Filter to exclude specific issue types. Applied after the include filter. | [optional] 
**exclude_severity** | **List[str]** | Filter to exclude specific severity levels. Applied after the include filter. | [optional] 
**issue_type** | **str** | IssueType to filter issues by type e.g. issue, incident, etc. | [optional] 
**filter_my_scans** | **bool** | Filter to only show scans created by the current API token | [optional] 
**organization** | **str** | Your GitHub organization name | [optional] 
**backfill_end_time** | **str** | Objects uploaded after this time are not read. Empty means continuous ingestion. | [optional] 
**log_group_name_prefix** | **str** | Value to filter log groups whose name starts with the provided prefix. | [optional] 
**alert_status** | **str** | Filter by alert status (active, cleared) | [optional] 
**parent_entity_id** | **str** | The system-generated ID of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**parent_entity_type** | **str** | The system-generated name of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**org_id** | **str** | Neat Pulse organisation ID (path parameter). An API key is bound to exactly one org, so this must be supplied per input instance. | 
**user_pool_id** | **str** | User Pool ID to extract users from | [optional] 
**bootstrap_servers** | **List[str]** |  | 
**start_offset** | [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**topic** | **str** | Pub/Sub topic to subscribe to | 
**api_key_id** | **str** | API Key ID for authentication | 
**domain_name** | **str** | TODO: Name of domain added on Polymer Hub portal | 
**actor_type** | **str** | Type of actor. Ex: &#39;APT&#39;, &#39;eCrime&#39;, &#39;Hacktivist&#39;, &#39;Insider Threat&#39;, &#39;Nation-State&#39;, &#39;Unknown&#39;, &#39;Other&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**cloud_type** | **str** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**sort** | **str** | Order fields in ascending or descending order. Ex: &#39;created_date|asc&#39;, &#39;created_date|desc&#39;. | [optional] 
**target_industries** | **str** | Industries targeted by the actor. Ex: &#39;Financial&#39;, &#39;Healthcare&#39;, &#39;Energy&#39;, &#39;Government&#39;, &#39;Manufacturing&#39;, &#39;Technology&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**aws_queue_url** | **str** | AWS SQS queue URL provided to you by the CrowdStrike Falcon console | 
**aws_region_name** | **str** | Name of the region where the queue resides | 
**aws_s3_url** | **str** | The URL of the S3 bucket | 
**visibility_timeout** | **int** | Time in seconds before a message is returned back to the SQS queue | [optional] 
**environment** | **str** | Method environment to connect to: production, sandbox, or development; empty means production. | 
**user_id** | **str** | ID of the user to harvest audit logs for | 
**application_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**indexes** | **List[str]** | Log indexes to search; empty searches all indexes. | [optional] 
**site** | **str** | Datadog site the organization is hosted on. | 
**category** | **str** | The Category of logs to query | 
**field_option** | [**TailscaleDeviceFields**](TailscaleDeviceFields.md) |  | 
**secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**alert_types** | **List[str]** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. | [optional] 
**include_documents** | **bool** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. | [optional] 
**mscore_gte** | **int** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. | [optional] 
**severities** | [**List[WizIssueSeverity]**](WizIssueSeverity.md) | @Description Filter Issues according to Control severity | [optional] 
**statuses** | **List[str]** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. | [optional] 
**truncate** | **int** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. | [optional] 
**cluster_name** | **str** | The name of the GKE cluster. | 
**namespace** | **str** | Your Endor Labs organization namespace (e.g., \&quot;your-org\&quot;) | 
**ingestion_delay** | **int** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. | [optional] 
**workspace_id** | **str** | The workspace ID of the Log Analytics workspace | 
**app_name** | **str** | The application name the connector uses to connect to the CrowdStrike data stream. It&#39;s important that this name is unique to avoid conflicts with other applications connecting to the same stream. You&#39;re advised to use a unique identifier for this application. For example, if you have 2 stream input connections they should not both share the same name. | [optional] 
**cloud** | **str** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**member_cid** | **str** | In environments where an entity (like an MSSP) manages security for multiple clients, each client is typically assigned a unique CID. This identifier allows the managing entity to access and operate within the specific customer&#39;s environment. This is crucial for scenarios where operational isolation between different clients&#39; data and configurations is necessary. | [optional] 
**password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**username** | **str** | Username of Oracle Cloud service user with permissions to access the resource | 
**pool** | **str** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**tenant** | **str** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) | 
**user_roles** | **List[str]** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 
**fetch_responses** | **bool** | When true, for each msgRq record the input issues a follow-up GET /model/v1/msgRs/{_Id} and attaches the response payload as an embedded \&quot;msgRs\&quot; field on the emitted record. Defaults to false | [optional] 
**record_type** | **str** | The type of record to generate | 
**fleet_url** | **str** | URL of the Fleet DM instance | 
**repo** | **str** | The name of the repository. | 
**max_job_execution_hours** | **int** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. | [optional] 
**owner** | **str** | The owner of the repository (user or organization). | 
**scope** | [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  | [optional] 
**webhook_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**repo_path** | **str** |  | [optional] 
**actions** | **List[str]** | Filter by specific actions. Use wildcards for broader matches (e.g., repo.*) | [optional] 
**actor** | **str** | Filter by the username that initiated the action | [optional] 
**country** | **str** | Filter by actor&#39;s country code (e.g., US) | [optional] 
**enterprise** | **str** | Your GitHub enterprise slug or ID | [optional] 
**include** | **str** | Event types to include. web: Gets all web (non-git) events. git: Gets git events. all: Gets both. | [optional] 
**repository** | **str** | Filter by repository (format: org-name/repo-name) | [optional] 
**user** | **str** | The username of the Snowflake account used to establish the connection. | 
**bot_actions_only** | **bool** | When true, only return events initiated by the Copilot bot (actor:Copilot). When false, return all Copilot events regardless of actor. | [optional] 
**personal_access_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**state** | **str** | State to filter issues by e.g. opened, closed | [optional] 
**confidential** | **bool** | Confidential to filter issues by confidentiality status. Confidential &#x3D; true means only show confidential issues. | [optional] 
**gitlab_url** | **str** | GitLab URL (for Custom-Urls when self hosting. Defaults to https://gitlab.com.) | 
**project_id** | **str** | The GCP project ID that contains the Pub/Sub subscription. | 
**with_label_details** | **bool** | Include label details in the response | [optional] 
**location** | **str** | The GCP location (region or zone) where the GKE cluster runs, e.g. us-central1. | 
**disable_per_user_insight** | **bool** | If true, suppresses the generation of per-user Insights in the response. Default is false. | [optional] 
**instance** | **str** | The Glean instance name (e.g. mycompany for mycompany-be.glean.com) | [optional] 
**bucket_name** | **str** | The name of the Google Cloud Storage bucket to use | 
**credentials_json** | [**ModelsSecret**](ModelsSecret.md) |  | 
**subscription** | **str** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. | 
**analyzer_arn** | **str** | The [ARN of the analyzer] to retrieve findings from. | [optional] 
**filters** | [**List[SecurityGroupsFilter]**](SecurityGroupsFilter.md) | Filters for the security groups | [optional] 
**epm_host** | **str** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. | 
**identity_host** | **str** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. | 
**oauth_app_id** | **str** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. | 
**set_ids** | **List[str]** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. | [optional] 
**event_types** | **List[str]** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. | 
**alert_type** | **str** | Filter by alert type (e.g., policy_violated, tag_conflict) | [optional] 
**embed** | **str** | Embed related resources in the data returned (e.g., read-consolidated-alert) | [optional] 
**primary_entity_type** | **str** | Filter by primary entity type (e.g., aws_ebs_volume, vmware_vm) | [optional] 
**primary_entity_value** | **str** | Filter by primary entity value (contains search) | [optional] 
**gti_score** | **int** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). | [optional] 
**audit_id** | **str** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. | 
**siem_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**control_ids** | **List[str]** | @Description Filter Issues created by specific control IDs | [optional] 
**has_note** | [**WizNoteFilter**](WizNoteFilter.md) |  | [optional] 
**has_remediation** | [**WizRemediationFilter**](WizRemediationFilter.md) |  | [optional] 
**has_service_ticket** | [**WizServiceTicketFilter**](WizServiceTicketFilter.md) |  | [optional] 
**issue_ids** | **List[str]** | @Description Filter only Issues that match these specific IDs | [optional] 
**issue_types** | [**List[WizIssueType]**](WizIssueType.md) | @Description Filter by Issue type | [optional] 
**project_ids** | **List[str]** | The GCP project IDs hosting Looker Core instances. | 
**related_entity_id** | **str** | @Description Filter by related entity ids | [optional] 
**resolution_reasons** | [**List[WizResolutionReason]**](WizResolutionReason.md) | @Description Filter Issues by resolution reason | [optional] 
**risk_equals_all** | [**List[WizRiskType]**](WizRiskType.md) | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name @Description All specified risks must be present | [optional] 
**risk_equals_any** | [**List[WizRiskType]**](WizRiskType.md) | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name | [optional] 
**search_query** | **str** | @Description Free text search on Issue title or object name @Description Returns NULL if no match is found | [optional] 
**security_scan** | **str** | @Description Filter by security scan source | [optional] 
**stack_layers** | [**List[WizStackLayer]**](WizStackLayer.md) | @Description Filter Issues from specific stack layers | [optional] 
**tenant_data_center** | **str** | DataCenter represents the tenant&#39;s data center location. Enter a tenant data center, e.g., \&quot;us1\&quot;, \&quot;us2\&quot;, \&quot;us3\&quot; | 
**sections** | **List[str]** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. | [optional] 
**domain** | **str** | Teleport proxy address (e.g., teleport.example.com:443). | 
**security_config** | [**KafkabaseSecurityConfig**](KafkabaseSecurityConfig.md) |  | [optional] 
**kms_type** | [**KmsKMSTtype**](KmsKMSTtype.md) |  | [optional] 
**audit_log_types** | **List[str]** | Filter audit logs by type(s). Available types: approval_requests, devices, endpoints, extensions, firewall. Leave empty to fetch all types. | [optional] 
**input_mode** | [**LogEventsStreamInputMode**](LogEventsStreamInputMode.md) |  | 
**log_categories** | **List[str]** | The audit log categories to ingest. | 
**account_type** | **str** | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. | [optional] 
**resource_type** | **str** | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. | [optional] 
**account_name** | **str** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). | [optional] 
**decode_base64_messages** | **bool** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. | [optional] 
**queue_name** | **str** | Queue name to consume from. | [optional] 
**visibility_timeout_seconds** | **int** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. | [optional] 
**log_type** | **str** | Which Redshift audit log to ingest. Must be one of the supported log types (connectionlog, userlog). | 
**certificate_id** | **str** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. | 
**record_type_ids** | **List[str]** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. | 
**event_states** | **List[str]** | State of events, can be multiple | [optional] 
**cvss_v3_severity** | [**NistCVSSV3Severity**](NistCVSSV3Severity.md) |  | [optional] 
**no_rejected** | **bool** | When true, exclude CVEs that are in the Rejected state. | [optional] 
**endpoint** | **str** | Endpoint URL for the object storage service (e.g., https://minio.example.com, https://s3.amazonaws.com) | 
**skip_ssl_verification** | **bool** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. | [optional] 
**use_path_style** | **bool** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. | [optional] 
**org_url** | **str** | The URL of the Okta organization | [optional] 
**subdomain** | **str** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. | 
**model** | **str** | Filter completions by model (e.g. gpt-4o). Leave empty to fetch all models. | [optional] 
**confidence** | **int** | Minimum confidence score for indicators (0-100). Defaults to 50. | [optional] 
**filter_mode** | **str** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. | [optional] 
**pattern_type** | **str** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. | [optional] 
**category_type** | **str** | The category of logs to pull | [optional] 
**compartment_ocid** | **str** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**fingerprint** | **str** | Fingerprint of the uploaded API signing key. | 
**private_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**private_key_passphrase** | [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**tenancy_ocid** | **str** | OCID of the tenancy the API signing key belongs to. | 
**user_ocid** | **str** | OCID of the API user the signing key is registered against. | 
**log_group_ocid** | **str** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. | [optional] 
**log_ocid** | **str** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. | [optional] 
**query_filter** | **str** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. | [optional] 
**github_app_installation_id** | **str** | GitHub App Installation ID (required when using GitHub App authentication) | [optional] 
**github_client_id** | **str** | GitHub Client ID (alternative to personal access token) | [optional] 
**url** | **str** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) | 
**webhook_types** | **List[str]** | WebhookTypes restricts which webhook_type values are emitted. Empty &#x3D; keep all. | [optional] 
**api_token** | [**ModelsSecret**](ModelsSecret.md) |  | 
**provider_alias** | **str** | Alias of the Prowler provider to trigger a scan for. This is the alias you set when adding the provider in the Prowler UI. | 
**provider_type** | **List[str]** | Filter findings by cloud provider type. Valid values: alibabacloud, aws, azure, cloudflare, gcp, github, googleworkspace, iac, image, kubernetes, m365, mongodbatlas, openstack, oraclecloud. | [optional] 
**domain_url** | **str** | Domain URL for the Salesforce instance | [optional] 
**insecure_skip_verify** | **bool** | Allow connections to consoles with self-signed or private-CA TLS certificates. | [optional] 
**db_instance_identifier** | **str** | Identifier of a specific RDS DB instance to scope ingestion. | 
**evaluation_context_identifier** | **str** | Filters proactive resource evaluations for a given infrastructure deployment. | [optional] 
**authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  | 
**search_delay_minutes** | **int** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. | [optional] 
**include_inactive** | **bool** | Include inactive users in the results | [optional] 
**include_planned_deletion** | **bool** | Whether or not to include secrets scheduled for deletion | [optional] 
**host_name** | **str** | For self-hosted, specify your host name here. Otherwise, leave it default as sentry.io. | 
**instance_name** | **str** | Name of the ServiceNow instance | 
**team_id** | **str** | Filter by the given team. | [optional] 
**account** | **str** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. | 
**role** | **str** | The name of the Role your service account was granted which can access the target data. | 
**warehouse** | **str** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. | 
**database** | **str** | The name of the Snowflake database to connect to and perform operations on | 
**port** | **int** | REST API port (default 8089) | [optional] 
**saved_search_names** | **List[str]** | Names of saved searches to ingest results for. | [optional] 
**realm** | **str** | Realm is the Splunk Observability Cloud realm (e.g., us0, us1, eu0). | [optional] 
**pre_shared_key** | [**ModelsSecret**](ModelsSecret.md) |  | 
**rate** | **int** | The rate at which to generate records (between 1 and 1000) per second | [optional] 
**custom_template** | **str** | A custom template using the functions we provide to generate demo data | [optional] 
**cert_fingerprints** | [**List[SyslogCertFingerprint]**](SyslogCertFingerprint.md) | CertFingerprints is an optional list of client cert SHA-256 fingerprints used to identify which pipeline an incoming syslog connection belongs to. | [optional] 
**tailnet_id** | **str** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. | 
**user_role_option** | [**TailscaleUserRole**](TailscaleUserRole.md) |  | [optional] 
**user_type_option** | [**TailscaleUserType**](TailscaleUserType.md) |  | [optional] 
**states** | **List[str]** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. Include FIXED to also receive remediation records. | [optional] 
**operation_names** | **List[str]** | Filter by specific operation names (optional) | [optional] 
**tenant_domain** | **str** | The Tines tenant domain (e.g., your-org.tines.com) | 
**user_ids** | **List[str]** | Filter by specific user IDs (optional) | [optional] 
**story_id** | **str** | Filter by the given story. | [optional] 
**tenant_url** | **str** | Unique URL for your Tines instance | 
**actor_sid** | **str** | Only includes events initiated by this Actor. Useful for auditing actions taken by specific users or API credentials. | [optional] 
**replication_start_time** | **str** | Only include events after this time for the initial sync. If not specified, returns all events from the start. Must be a valid ISO 8601 formatted datetime string: yyyy-MM-dd&#39;T&#39;HH:mm:ss&#39;Z&#39; | [optional] 
**resource_sid** | **str** | Only include events that refer to this resource. Useful for discovering the history of a specific resource. | [optional] 
**streams** | **List[str]** | ServiceNow streams to fetch data from | [optional] 
**severity_filter** | **List[str]** | Optional filter: restrict returned findings to the specified CVSS severity levels. | [optional] 
**status_filter** | **List[str]** | Optional filter: restrict returned detections to the specified statuses. | [optional] 
**cloud_provider** | **str** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. | 
**enrich_details** | **bool** | Fetch each detection&#39;s detail record and add it under detail_record. | [optional] 
**with_payload** | **bool** | Whether to include detailed payload information in the events. | [optional] 
**customer_id** | **str** | Optional: Filter audit logs by specific customer ID | [optional] 
**asset_status** | [**List[WizAssetStatus]**](WizAssetStatus.md) | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. | [optional] 
**detection_method** | [**List[WizDetectionMethod]**](WizDetectionMethod.md) | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. | [optional] 
**vendor_severity** | [**List[WizVendorSeverity]**](WizVendorSeverity.md) | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; | [optional] 
**account_info** | **str** | Account Info - Colon separated strings containing Bank ID and Account Number | 
**gateway_entity_id** | **str** | Entity ID provided by Wells Fargo during initial company setup | [optional] 
**sub_domain** | **str** | This is the subdomain found in your Zendesk account URL For example, if the URL is https://demo.zendesk.com then the subdomain will be demo | 

## Example

```python
from monad.models.secret_processesor_input_config_settings import SecretProcessesorInputConfigSettings

# TODO update the JSON string below
json = "{}"
# create an instance of SecretProcessesorInputConfigSettings from a JSON string
secret_processesor_input_config_settings_instance = SecretProcessesorInputConfigSettings.from_json(json)
# print the JSON string representation of the object
print(SecretProcessesorInputConfigSettings.to_json())

# convert the object into a dict
secret_processesor_input_config_settings_dict = secret_processesor_input_config_settings_instance.to_dict()
# create an instance of SecretProcessesorInputConfigSettings from a dict
secret_processesor_input_config_settings_from_dict = SecretProcessesorInputConfigSettings.from_dict(secret_processesor_input_config_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


