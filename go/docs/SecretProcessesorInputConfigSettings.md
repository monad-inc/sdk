# SecretProcessesorInputConfigSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**BackfillStartTime** | Pointer to **string** | Date to start fetching data from. If not specified, data from 6 months ago up till now from zoom is fetched on the first sync. All syncs thereafter will be incremental. | [optional] 
**BaseUrl** | **string** | The base URL of your Workato instance. This varies by region (e.g., https://www.workato.com for US, https://app.eu.workato.com for EU, https://app.sg.workato.com for Singapore). | 
**UseSyntheticData** | Pointer to **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**ActionFilter** | Pointer to **string** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. | [optional] 
**ClientId** | **string** | OAuth2 Client ID for authenticating with the Workiva API | 
**CloudId** | Pointer to **string** | This is your cloudID in atlassian.  To get it visit https://&lt;domain&gt;.atlassian.net/_edge/tenant_info | [optional] 
**RateLimit** | Pointer to [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**RepositoryId** | Pointer to **string** | RepositoryID is an optional Aikido repository ID to scope results. | [optional] 
**Search** | Pointer to **string** | Free-text search term to filter activity log entries. | [optional] 
**UserTypeFilter** | Pointer to **string** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. | [optional] 
**Cron** | **string** | Cron expression to schedule the data collection. | 
**FilterCodeRepoId** | Pointer to **string** | Filter issues to only those belonging to a given code repo. | [optional] 
**FilterContainerRepoId** | Pointer to **string** | Filter issues to only those belonging to a given container repo. | [optional] 
**FilterIssueType** | Pointer to **string** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. | [optional] 
**FilterLanguage** | Pointer to **string** | Filter issues by programming language, e.g. JS, GO, PY. | [optional] 
**FilterSeverity** | Pointer to **string** | Filter issues by severity. Allowed values: critical, high, medium, low. | [optional] 
**FilterStatus** | Pointer to **string** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. | [optional] 
**Project** | **string** | The GCP project ID containing the BigQuery dataset | 
**Service** | **string** | Service to query events for. | 
**ClientSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ClusterResourceId** | Pointer to **string** |  | [optional] 
**LogCategory** | **string** |  | 
**Source** | [**SnowflakeAuthenticationLogsSource**](SnowflakeAuthenticationLogsSource.md) |  | 
**TenantId** | **string** | The Azure Entra ID tenant (directory) ID. | 
**Types** | Pointer to **[]string** | Types restricts which indicator types are emitted; empty emits all types. | [optional] 
**Auth** | [**ZendeskAuditLogsAuthConfig**](ZendeskAuditLogsAuthConfig.md) |  | 
**AuthUrl** | Pointer to **string** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. | [optional] 
**EventType** | Pointer to **string** | Only includes events of a specific event type: https://www.twilio.com/docs/usage/monitor-events#event-types | [optional] 
**OrganizationIds** | Pointer to **[]string** | List of Anthropic organization IDs to fetch projects for. If not specified, projects for all organizations accessible by the provided access key will be fetched. | [optional] 
**IntervalSeconds** | Pointer to **int32** | Time interval in seconds between consecutive GraphQL API calls | [optional] 
**AuditLogLevel** | [**ArmorcodeAuditLogsAuditLogLevel**](ArmorcodeAuditLogsAuditLogLevel.md) |  | 
**Email** | **string** | Email address to use to authenticate with Google Cloud (required for service_account auth). | 
**Audience** | **string** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ | 
**AuthType** | **string** | Authentication type (service_account or oauth) | 
**Host** | **string** | The API hostname for your Duo Security integration. | 
**AuthConfig** | Pointer to [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  | [optional] 
**Region** | **string** | Region selects the Veracode API endpoint. Must be \&quot;US\&quot; or \&quot;EU\&quot;. | 
**ResourceTypes** | **[]string** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). | 
**RoleArn** | Pointer to **string** | The ARN of the IAM role to assume for accessing the SQS queue. | [optional] 
**Severity** | Pointer to **string** | Optional filter: only collect detections of this severity. The API accepts one severity per request. | [optional] 
**Accounts** | Pointer to [**[]AwsIamAliasesAccount**](AwsIamAliasesAccount.md) | List of AWS accounts to fetch IAM aliases from | [optional] 
**ChildType** | Pointer to [**TypesChildType**](TypesChildType.md) |  | [optional] 
**ParentId** | Pointer to **string** | Parent ID to list children for | [optional] 
**Bucket** | **string** | Name of the S3 bucket that receives Redshift audit logs. | 
**Compression** | **string** | Compression format of the objects | 
**Format** | **string** | File format of the objects | 
**KeyFilter** | Pointer to [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  | [optional] 
**PartitionFormat** | **string** | Partition format of your bucket. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), or simple date (&#39;2024/01/01&#39;). | 
**Prefix** | Pointer to **string** | Prefix of the audit log keys, up to (but not including) the date partition — e.g. \&quot;AWSLogs/123456789012/redshift/us-east-1\&quot;. If you configured a custom S3 key prefix for audit logging, include it here. | [optional] 
**RecordLocation** | Pointer to **string** | JSONPath location of the records array in the GraphQL response | [optional] 
**Schema** | **string** | The schema within the Snowflake database where the target table resides. | 
**DisableBodyInlining** | Pointer to **bool** | Off by default so a zero value inlines bodies. | [optional] 
**MaxInlineBodyBytes** | Pointer to **int32** | 0 means defaultMaxInlineBodyBytes. | [optional] 
**QueueUrl** | **string** | The URL of the SQS queue to poll for messages. | 
**UseFips** | Pointer to **bool** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). | [optional] 
**UsesSns** | Pointer to **bool** |  | [optional] 
**WithMetadata** | Pointer to **bool** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. | [optional] 
**ChunkingMode** | Pointer to [**AwsSqsS3CloudtrailChunkingMode**](AwsSqsS3CloudtrailChunkingMode.md) |  | [optional] 
**ExcludeDigestFiles** | Pointer to **bool** | ExcludeDigestFiles skips keys containing \&quot;/CloudTrail-Digest/\&quot; (hash signatures, not events). | [optional] 
**CorrelationId** | Pointer to **string** | The correlation ID of the log | [optional] 
**ResourceGroupName** | Pointer to **string** | The name of the resource group containing the virtual network | [optional] 
**ResourceProvider** | Pointer to **string** | The provider of the resource | [optional] 
**ResourceUri** | Pointer to **string** | The URI of the resource | [optional] 
**SubscriptionId** | Pointer to **string** | The Pub/Sub subscription name to pull messages from. | [optional] 
**AccountUrl** | Pointer to **string** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**Container** | Pointer to **string** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**PartitionFormatTemplate** | Pointer to **string** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. | [optional] 
**ConsumerGroup** | **string** |  | 
**EventHubName** | Pointer to **string** | The name of the specific Event Hub to consume from | [optional] 
**EventHubNamespace** | Pointer to **string** | The fully qualified namespace URL (e.g., &#x60;your-namespace.servicebus.windows.net&#x60;) | [optional] 
**LookbackDuration** | Pointer to **string** | Initial lookback duration for first sync (e.g., \&quot;24h\&quot;, \&quot;168h\&quot;). Respects API retention limits. | [optional] 
**StorageAccountUrl** | Pointer to **string** | The Azure storage account URL where flow logs are stored | [optional] 
**VirtualNetworkName** | Pointer to **string** | The name of the virtual network for which flow logs are being collected | [optional] 
**IngestionLagSeconds** | Pointer to **int32** |  | [optional] 
**LogGroupName** | Pointer to **string** |  | [optional] 
**Dataset** | Pointer to **string** | The BigQuery dataset ID containing the table | [optional] 
**Query** | **string** | Optional custom query to use instead of table (must include timestamp_column) | 
**Table** | Pointer to **string** | The name of the table in Snowflake to query data from. | [optional] 
**TimestampColumn** | **string** | The column containing timestamp values used for incremental loading | 
**ImportHistoricalData** | Pointer to **bool** | On the first sync, also import up to 14 days of historical events (Box&#39;s streaming retention limit). Off by default, and existing pipelines running are not affected. For older data, use Box Reports: https://docs.box.com/en/box-admin-tools/reporting-and-insights/using-reports. | [optional] 
**FilterTerm** | Pointer to **string** | Limits the results to only users whose name or login start with the search term. | [optional] 
**OrganizationId** | **string** | The Workiva organization ID to fetch activity logs from | 
**Hostname** | Pointer to **string** | The Brinqa environment hostname (e.g., \&quot;ssb.brinqa.net\&quot;) | [optional] 
**OrgSlug** | **string** | The ID or slug of the organization | 
**EnablePagination** | Pointer to **bool** | Enable pagination support | [optional] 
**GraphqlQuery** | Pointer to **string** | The GraphQL query to execute against the endpoint to fetch data | [optional] 
**HasNextPagePath** | Pointer to **string** | JSONPath location to check if there are more pages | [optional] 
**PaginationCursorPath** | Pointer to **string** | JSONPath location for pagination cursor/token | [optional] 
**Variables** | Pointer to [**[]MonadGraphqlInputVariable**](MonadGraphqlInputVariable.md) | GraphQL query variables to pass with each request | [optional] 
**AccountId** | **string** | Account ID for the input | 
**AssetTypes** | [**[]WizAssetType**](WizAssetType.md) | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. | 
**ResourceNames** | Pointer to **[]string** | The resources to query logs from. | [optional] 
**EndpointUrl** | **string** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. | 
**Result** | Pointer to [**[]WizResult**](WizResult.md) | Result types for Wiz. Ex: &#39;PASSED&#39;, &#39;FAILED&#39;, &#39;ERROR&#39;, &#39;NOT ASSESSED&#39;. | [optional] 
**Status** | Pointer to [**[]WizStatus**](WizStatus.md) | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. | [optional] 
**EnableProtoPayloadParsing** | Pointer to **bool** | Enables automatic parsing of embedded protocol buffer payloads within the input. | [optional] 
**Filter** | Pointer to [**CognitoUsersFilter**](CognitoUsersFilter.md) |  | [optional] 
**CloudPlatform** | Pointer to [**[]WizCloudPlatform**](WizCloudPlatform.md) | Cloud Platform types for Wiz. Ex: &#39;AWS&#39;, &#39;AZURE&#39;, &#39;GCP&#39;. | [optional] 
**EntityType** | [**[]WizEntityType**](WizEntityType.md) | Entity types for Wiz. | 
**FullSnapshot** | Pointer to **bool** | Re-fetch every resource of the selected entity types on each sync instead of only resources updated since the last sync. | [optional] 
**Interval** | Pointer to **int32** | How often to check for new alerts in seconds | [optional] 
**IdentityProviders** | Pointer to **[]string** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. | [optional] 
**ZoneIds** | Pointer to **[]string** | List of zone IDs (for zone-level rulesets). If empty and AccountID is not specified, fetches from all zones. | [optional] 
**IncludeBotFields** | Pointer to **bool** | Include Bot Management fields (requires Enterprise plan with Bot Management add-on) | [optional] 
**ZoneId** | Pointer to **string** | Cloudflare Zone ID | [optional] 
**Fields** | Pointer to **[]string** | Fields to include in the query. Leave empty to use default curated list. Only fields available to your account will be included (validated against API). Maximum 50 fields due to API constraints. | [optional] 
**ExcludeCdnCgi** | Pointer to **bool** | Exclude connections to Cloudflare /cdn-cgi paths. Default: true | [optional] 
**ExcludeIssueType** | Pointer to **[]string** | Filter to exclude specific issue types. Applied after the include filter. | [optional] 
**ExcludeSeverity** | Pointer to **[]string** | Filter to exclude specific severity levels. Applied after the include filter. | [optional] 
**IssueType** | Pointer to **string** | IssueType to filter issues by type e.g. issue, incident, etc. | [optional] 
**FilterMyScans** | Pointer to **bool** | Filter to only show scans created by the current API token | [optional] 
**Organization** | Pointer to **string** | Your GitHub organization name | [optional] 
**BackfillEndTime** | Pointer to **string** | Objects uploaded after this time are not read. Empty means continuous ingestion. | [optional] 
**LogGroupNamePrefix** | Pointer to **string** | Value to filter log groups whose name starts with the provided prefix. | [optional] 
**AlertStatus** | Pointer to **string** | Filter by alert status (active, cleared) | [optional] 
**ParentEntityId** | Pointer to **string** | The system-generated ID of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**ParentEntityType** | Pointer to **string** | The system-generated name of the parent entity that is associated with the primary entity affected by the alert. | [optional] 
**OrgId** | **string** | Neat Pulse organisation ID (path parameter). An API key is bound to exactly one org, so this must be supplied per input instance. | 
**UserPoolId** | Pointer to **string** | User Pool ID to extract users from | [optional] 
**BootstrapServers** | **[]string** |  | 
**StartOffset** | Pointer to [**KafkabaseStartOffset**](KafkabaseStartOffset.md) |  | [optional] 
**Topic** | **string** | Pub/Sub topic to subscribe to | 
**ApiKeyId** | **string** | API Key ID for authentication | 
**DomainName** | **string** | TODO: Name of domain added on Polymer Hub portal | 
**ActorType** | Pointer to **string** | Type of actor. Ex: &#39;APT&#39;, &#39;eCrime&#39;, &#39;Hacktivist&#39;, &#39;Insider Threat&#39;, &#39;Nation-State&#39;, &#39;Unknown&#39;, &#39;Other&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**CloudType** | Pointer to **string** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**Sort** | Pointer to **string** | Order fields in ascending or descending order. Ex: &#39;created_date|asc&#39;, &#39;created_date|desc&#39;. | [optional] 
**TargetIndustries** | Pointer to **string** | Industries targeted by the actor. Ex: &#39;Financial&#39;, &#39;Healthcare&#39;, &#39;Energy&#39;, &#39;Government&#39;, &#39;Manufacturing&#39;, &#39;Technology&#39;, etc. Select &#39;None&#39; for no preference. | [optional] 
**AwsQueueUrl** | **string** | AWS SQS queue URL provided to you by the CrowdStrike Falcon console | 
**AwsRegionName** | **string** | Name of the region where the queue resides | 
**AwsS3Url** | **string** | The URL of the S3 bucket | 
**VisibilityTimeout** | Pointer to **int32** | Time in seconds before a message is returned back to the SQS queue | [optional] 
**Environment** | **string** | Method environment to connect to: production, sandbox, or development; empty means production. | 
**UserId** | **string** | ID of the user to harvest audit logs for | 
**ApplicationKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Indexes** | Pointer to **[]string** | Log indexes to search; empty searches all indexes. | [optional] 
**Site** | **string** | Datadog site the organization is hosted on. | 
**Category** | **string** | The Category of logs to query | 
**FieldOption** | [**TailscaleDeviceFields**](TailscaleDeviceFields.md) |  | 
**Secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**AlertTypes** | Pointer to **[]string** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. | [optional] 
**IncludeDocuments** | Pointer to **bool** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. | [optional] 
**MscoreGte** | Pointer to **int32** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. | [optional] 
**Severities** | Pointer to [**[]WizIssueSeverity**](WizIssueSeverity.md) | @Description Filter Issues according to Control severity | [optional] 
**Statuses** | Pointer to **[]string** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. | [optional] 
**Truncate** | Pointer to **int32** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. | [optional] 
**ClusterName** | **string** | The name of the GKE cluster. | 
**Namespace** | **string** | Your Endor Labs organization namespace (e.g., \&quot;your-org\&quot;) | 
**IngestionDelay** | Pointer to **int32** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. | [optional] 
**WorkspaceId** | **string** | The workspace ID of the Log Analytics workspace | 
**AppName** | Pointer to **string** | The application name the connector uses to connect to the CrowdStrike data stream. It&#39;s important that this name is unique to avoid conflicts with other applications connecting to the same stream. You&#39;re advised to use a unique identifier for this application. For example, if you have 2 stream input connections they should not both share the same name. | [optional] 
**Cloud** | Pointer to **string** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. | [optional] 
**MemberCid** | Pointer to **string** | In environments where an entity (like an MSSP) manages security for multiple clients, each client is typically assigned a unique CID. This identifier allows the managing entity to access and operate within the specific customer&#39;s environment. This is crucial for scenarios where operational isolation between different clients&#39; data and configurations is necessary. | [optional] 
**Password** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Username** | **string** | Username of Oracle Cloud service user with permissions to access the resource | 
**Pool** | Pointer to **string** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. | [optional] 
**Tenant** | **string** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) | 
**UserRoles** | **[]string** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. | 
**FetchResponses** | Pointer to **bool** | When true, for each msgRq record the input issues a follow-up GET /model/v1/msgRs/{_Id} and attaches the response payload as an embedded \&quot;msgRs\&quot; field on the emitted record. Defaults to false | [optional] 
**RecordType** | **string** | The type of record to generate | 
**FleetUrl** | **string** | URL of the Fleet DM instance | 
**Repo** | **string** | The name of the repository. | 
**MaxJobExecutionHours** | Pointer to **int32** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. | [optional] 
**Owner** | **string** | The owner of the repository (user or organization). | 
**Scope** | Pointer to [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  | [optional] 
**WebhookSecret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**RepoPath** | Pointer to **string** |  | [optional] 
**Actions** | Pointer to **[]string** | Filter by specific actions. Use wildcards for broader matches (e.g., repo.*) | [optional] 
**Actor** | Pointer to **string** | Filter by the username that initiated the action | [optional] 
**Country** | Pointer to **string** | Filter by actor&#39;s country code (e.g., US) | [optional] 
**Enterprise** | Pointer to **string** | Your GitHub enterprise slug or ID | [optional] 
**Include** | Pointer to **string** | Event types to include. web: Gets all web (non-git) events. git: Gets git events. all: Gets both. | [optional] 
**Repository** | Pointer to **string** | Filter by repository (format: org-name/repo-name) | [optional] 
**User** | **string** | The username of the Snowflake account used to establish the connection. | 
**BotActionsOnly** | Pointer to **bool** | When true, only return events initiated by the Copilot bot (actor:Copilot). When false, return all Copilot events regardless of actor. | [optional] 
**PersonalAccessToken** | [**ModelsSecret**](ModelsSecret.md) |  | 
**State** | Pointer to **string** | State to filter issues by e.g. opened, closed | [optional] 
**Confidential** | Pointer to **bool** | Confidential to filter issues by confidentiality status. Confidential &#x3D; true means only show confidential issues. | [optional] 
**GitlabUrl** | **string** | GitLab URL (for Custom-Urls when self hosting. Defaults to https://gitlab.com.) | 
**ProjectId** | **string** | The GCP project ID that contains the Pub/Sub subscription. | 
**WithLabelDetails** | Pointer to **bool** | Include label details in the response | [optional] 
**Location** | **string** | The GCP location (region or zone) where the GKE cluster runs, e.g. us-central1. | 
**DisablePerUserInsight** | Pointer to **bool** | If true, suppresses the generation of per-user Insights in the response. Default is false. | [optional] 
**Instance** | Pointer to **string** | The Glean instance name (e.g. mycompany for mycompany-be.glean.com) | [optional] 
**BucketName** | **string** | The name of the Google Cloud Storage bucket to use | 
**CredentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Subscription** | **string** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. | 
**AnalyzerArn** | Pointer to **string** | The [ARN of the analyzer] to retrieve findings from. | [optional] 
**Filters** | Pointer to [**[]SecurityGroupsFilter**](SecurityGroupsFilter.md) | Filters for the security groups | [optional] 
**EpmHost** | **string** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. | 
**IdentityHost** | **string** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. | 
**OauthAppId** | **string** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. | 
**SetIds** | Pointer to **[]string** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. | [optional] 
**EventTypes** | **[]string** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. | 
**AlertType** | Pointer to **string** | Filter by alert type (e.g., policy_violated, tag_conflict) | [optional] 
**Embed** | Pointer to **string** | Embed related resources in the data returned (e.g., read-consolidated-alert) | [optional] 
**PrimaryEntityType** | Pointer to **string** | Filter by primary entity type (e.g., aws_ebs_volume, vmware_vm) | [optional] 
**PrimaryEntityValue** | Pointer to **string** | Filter by primary entity value (contains search) | [optional] 
**GtiScore** | Pointer to **int32** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). | [optional] 
**AuditId** | **string** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. | 
**SiemKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ControlIds** | Pointer to **[]string** | @Description Filter Issues created by specific control IDs | [optional] 
**HasNote** | Pointer to [**WizNoteFilter**](WizNoteFilter.md) |  | [optional] 
**HasRemediation** | Pointer to [**WizRemediationFilter**](WizRemediationFilter.md) |  | [optional] 
**HasServiceTicket** | Pointer to [**WizServiceTicketFilter**](WizServiceTicketFilter.md) |  | [optional] 
**IssueIds** | Pointer to **[]string** | @Description Filter only Issues that match these specific IDs | [optional] 
**IssueTypes** | Pointer to [**[]WizIssueType**](WizIssueType.md) | @Description Filter by Issue type | [optional] 
**ProjectIds** | **[]string** | The GCP project IDs hosting Looker Core instances. | 
**RelatedEntityId** | Pointer to **string** | @Description Filter by related entity ids | [optional] 
**ResolutionReasons** | Pointer to [**[]WizResolutionReason**](WizResolutionReason.md) | @Description Filter Issues by resolution reason | [optional] 
**RiskEqualsAll** | Pointer to [**[]WizRiskType**](WizRiskType.md) | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name @Description All specified risks must be present | [optional] 
**RiskEqualsAny** | Pointer to [**[]WizRiskType**](WizRiskType.md) | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name | [optional] 
**SearchQuery** | Pointer to **string** | @Description Free text search on Issue title or object name @Description Returns NULL if no match is found | [optional] 
**SecurityScan** | Pointer to **string** | @Description Filter by security scan source | [optional] 
**StackLayers** | Pointer to [**[]WizStackLayer**](WizStackLayer.md) | @Description Filter Issues from specific stack layers | [optional] 
**TenantDataCenter** | **string** | DataCenter represents the tenant&#39;s data center location. Enter a tenant data center, e.g., \&quot;us1\&quot;, \&quot;us2\&quot;, \&quot;us3\&quot; | 
**Sections** | Pointer to **[]string** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. | [optional] 
**Domain** | **string** | Teleport proxy address (e.g., teleport.example.com:443). | 
**SecurityConfig** | Pointer to [**KafkabaseSecurityConfig**](KafkabaseSecurityConfig.md) |  | [optional] 
**KmsType** | Pointer to [**KmsKMSTtype**](KmsKMSTtype.md) |  | [optional] 
**AuditLogTypes** | Pointer to **[]string** | Filter audit logs by type(s). Available types: approval_requests, devices, endpoints, extensions, firewall. Leave empty to fetch all types. | [optional] 
**InputMode** | [**LogEventsStreamInputMode**](LogEventsStreamInputMode.md) |  | 
**LogCategories** | **[]string** | The audit log categories to ingest. | 
**AccountType** | Pointer to **string** | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. | [optional] 
**ResourceType** | Pointer to **string** | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. | [optional] 
**AccountName** | Pointer to **string** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). | [optional] 
**DecodeBase64Messages** | Pointer to **bool** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. | [optional] 
**QueueName** | Pointer to **string** | Queue name to consume from. | [optional] 
**VisibilityTimeoutSeconds** | Pointer to **int32** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. | [optional] 
**LogType** | **string** | Which Redshift audit log to ingest. Must be one of the supported log types (connectionlog, userlog). | 
**CertificateId** | **string** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. | 
**RecordTypeIds** | **[]string** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. | 
**EventStates** | Pointer to **[]string** | State of events, can be multiple | [optional] 
**CvssV3Severity** | Pointer to [**NistCVSSV3Severity**](NistCVSSV3Severity.md) |  | [optional] 
**NoRejected** | Pointer to **bool** | When true, exclude CVEs that are in the Rejected state. | [optional] 
**Endpoint** | **string** | Endpoint URL for the object storage service (e.g., https://minio.example.com, https://s3.amazonaws.com) | 
**SkipSslVerification** | Pointer to **bool** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. | [optional] 
**UsePathStyle** | Pointer to **bool** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. | [optional] 
**OrgUrl** | Pointer to **string** | The URL of the Okta organization | [optional] 
**Subdomain** | **string** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. | 
**Model** | Pointer to **string** | Filter completions by model (e.g. gpt-4o). Leave empty to fetch all models. | [optional] 
**Confidence** | Pointer to **int32** | Minimum confidence score for indicators (0-100). Defaults to 50. | [optional] 
**FilterMode** | Pointer to **string** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. | [optional] 
**PatternType** | Pointer to **string** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. | [optional] 
**CategoryType** | Pointer to **string** | The category of logs to pull | [optional] 
**CompartmentOcid** | **string** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. | 
**Fingerprint** | **string** | Fingerprint of the uploaded API signing key. | 
**PrivateKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**PrivateKeyPassphrase** | Pointer to [**ModelsSecret**](ModelsSecret.md) |  | [optional] 
**TenancyOcid** | **string** | OCID of the tenancy the API signing key belongs to. | 
**UserOcid** | **string** | OCID of the API user the signing key is registered against. | 
**LogGroupOcid** | Pointer to **string** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. | [optional] 
**LogOcid** | Pointer to **string** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. | [optional] 
**QueryFilter** | Pointer to **string** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. | [optional] 
**GithubAppInstallationId** | Pointer to **string** | GitHub App Installation ID (required when using GitHub App authentication) | [optional] 
**GithubClientId** | Pointer to **string** | GitHub Client ID (alternative to personal access token) | [optional] 
**Url** | **string** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) | 
**WebhookTypes** | Pointer to **[]string** | WebhookTypes restricts which webhook_type values are emitted. Empty &#x3D; keep all. | [optional] 
**ApiToken** | [**ModelsSecret**](ModelsSecret.md) |  | 
**ProviderAlias** | **string** | Alias of the Prowler provider to trigger a scan for. This is the alias you set when adding the provider in the Prowler UI. | 
**ProviderType** | Pointer to **[]string** | Filter findings by cloud provider type. Valid values: alibabacloud, aws, azure, cloudflare, gcp, github, googleworkspace, iac, image, kubernetes, m365, mongodbatlas, openstack, oraclecloud. | [optional] 
**DomainUrl** | Pointer to **string** | Domain URL for the Salesforce instance | [optional] 
**InsecureSkipVerify** | Pointer to **bool** | Allow connections to consoles with self-signed or private-CA TLS certificates. | [optional] 
**DbInstanceIdentifier** | **string** | Identifier of a specific RDS DB instance to scope ingestion. | 
**EvaluationContextIdentifier** | Pointer to **string** | Filters proactive resource evaluations for a given infrastructure deployment. | [optional] 
**Authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  | 
**SearchDelayMinutes** | Pointer to **int32** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. | [optional] 
**IncludeInactive** | Pointer to **bool** | Include inactive users in the results | [optional] 
**IncludePlannedDeletion** | Pointer to **bool** | Whether or not to include secrets scheduled for deletion | [optional] 
**HostName** | **string** | For self-hosted, specify your host name here. Otherwise, leave it default as sentry.io. | 
**InstanceName** | **string** | Name of the ServiceNow instance | 
**TeamId** | Pointer to **string** | Filter by the given team. | [optional] 
**Account** | **string** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. | 
**Role** | **string** | The name of the Role your service account was granted which can access the target data. | 
**Warehouse** | **string** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. | 
**Database** | **string** | The name of the Snowflake database to connect to and perform operations on | 
**Port** | Pointer to **int32** | REST API port (default 8089) | [optional] 
**SavedSearchNames** | Pointer to **[]string** | Names of saved searches to ingest results for. | [optional] 
**Realm** | Pointer to **string** | Realm is the Splunk Observability Cloud realm (e.g., us0, us1, eu0). | [optional] 
**PreSharedKey** | [**ModelsSecret**](ModelsSecret.md) |  | 
**Rate** | Pointer to **int32** | The rate at which to generate records (between 1 and 1000) per second | [optional] 
**CustomTemplate** | Pointer to **string** | A custom template using the functions we provide to generate demo data | [optional] 
**CertFingerprints** | Pointer to [**[]SyslogCertFingerprint**](SyslogCertFingerprint.md) | CertFingerprints is an optional list of client cert SHA-256 fingerprints used to identify which pipeline an incoming syslog connection belongs to. | [optional] 
**TailnetId** | **string** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. | 
**UserRoleOption** | Pointer to [**TailscaleUserRole**](TailscaleUserRole.md) |  | [optional] 
**UserTypeOption** | Pointer to [**TailscaleUserType**](TailscaleUserType.md) |  | [optional] 
**States** | Pointer to **[]string** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. Include FIXED to also receive remediation records. | [optional] 
**OperationNames** | Pointer to **[]string** | Filter by specific operation names (optional) | [optional] 
**TenantDomain** | **string** | The Tines tenant domain (e.g., your-org.tines.com) | 
**UserIds** | Pointer to **[]string** | Filter by specific user IDs (optional) | [optional] 
**StoryId** | Pointer to **string** | Filter by the given story. | [optional] 
**TenantUrl** | **string** | Unique URL for your Tines instance | 
**ActorSid** | Pointer to **string** | Only includes events initiated by this Actor. Useful for auditing actions taken by specific users or API credentials. | [optional] 
**ReplicationStartTime** | Pointer to **string** | Only include events after this time for the initial sync. If not specified, returns all events from the start. Must be a valid ISO 8601 formatted datetime string: yyyy-MM-dd&#39;T&#39;HH:mm:ss&#39;Z&#39; | [optional] 
**ResourceSid** | Pointer to **string** | Only include events that refer to this resource. Useful for discovering the history of a specific resource. | [optional] 
**Streams** | Pointer to **[]string** | ServiceNow streams to fetch data from | [optional] 
**SeverityFilter** | Pointer to **[]string** | Optional filter: restrict returned findings to the specified CVSS severity levels. | [optional] 
**StatusFilter** | Pointer to **[]string** | Optional filter: restrict returned detections to the specified statuses. | [optional] 
**CloudProvider** | **string** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. | 
**EnrichDetails** | Pointer to **bool** | Fetch each detection&#39;s detail record and add it under detail_record. | [optional] 
**WithPayload** | Pointer to **bool** | Whether to include detailed payload information in the events. | [optional] 
**CustomerId** | Pointer to **string** | Optional: Filter audit logs by specific customer ID | [optional] 
**AssetStatus** | Pointer to [**[]WizAssetStatus**](WizAssetStatus.md) | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. | [optional] 
**DetectionMethod** | Pointer to [**[]WizDetectionMethod**](WizDetectionMethod.md) | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. | [optional] 
**VendorSeverity** | Pointer to [**[]WizVendorSeverity**](WizVendorSeverity.md) | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; | [optional] 
**AccountInfo** | **string** | Account Info - Colon separated strings containing Bank ID and Account Number | 
**GatewayEntityId** | Pointer to **string** | Entity ID provided by Wells Fargo during initial company setup | [optional] 
**SubDomain** | **string** | This is the subdomain found in your Zendesk account URL For example, if the URL is https://demo.zendesk.com then the subdomain will be demo | 

## Methods

### NewSecretProcessesorInputConfigSettings

`func NewSecretProcessesorInputConfigSettings(apiKey ModelsSecret, baseUrl string, clientId string, cron string, project string, service string, clientSecret ModelsSecret, logCategory string, source SnowflakeAuthenticationLogsSource, tenantId string, auth ZendeskAuditLogsAuthConfig, auditLogLevel ArmorcodeAuditLogsAuditLogLevel, email string, audience string, authType string, host string, region string, resourceTypes []string, bucket string, compression string, format string, partitionFormat string, schema string, queueUrl string, consumerGroup string, query string, timestampColumn string, organizationId string, orgSlug string, accountId string, assetTypes []WizAssetType, endpointUrl string, entityType []WizEntityType, orgId string, bootstrapServers []string, topic string, apiKeyId string, domainName string, awsQueueUrl string, awsRegionName string, awsS3Url string, environment string, userId string, applicationKey ModelsSecret, site string, category string, fieldOption TailscaleDeviceFields, secret ModelsSecret, clusterName string, namespace string, workspaceId string, password ModelsSecret, username string, tenant string, userRoles []string, recordType string, fleetUrl string, repo string, owner string, webhookSecret ModelsSecret, user string, personalAccessToken ModelsSecret, gitlabUrl string, projectId string, location string, bucketName string, credentialsJson ModelsSecret, subscription string, epmHost string, identityHost string, oauthAppId string, eventTypes []string, auditId string, siemKey ModelsSecret, projectIds []string, tenantDataCenter string, domain string, inputMode LogEventsStreamInputMode, logCategories []string, logType string, certificateId string, recordTypeIds []string, endpoint string, subdomain string, compartmentOcid string, fingerprint string, privateKey ModelsSecret, tenancyOcid string, userOcid string, url string, apiToken ModelsSecret, providerAlias string, dbInstanceIdentifier string, authentication SailpointEventsAuthConfig, hostName string, instanceName string, account string, role string, warehouse string, database string, preSharedKey ModelsSecret, tailnetId string, tenantDomain string, tenantUrl string, cloudProvider string, accountInfo string, subDomain string, ) *SecretProcessesorInputConfigSettings`

NewSecretProcessesorInputConfigSettings instantiates a new SecretProcessesorInputConfigSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecretProcessesorInputConfigSettingsWithDefaults

`func NewSecretProcessesorInputConfigSettingsWithDefaults() *SecretProcessesorInputConfigSettings`

NewSecretProcessesorInputConfigSettingsWithDefaults instantiates a new SecretProcessesorInputConfigSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *SecretProcessesorInputConfigSettings) GetApiKey() ModelsSecret`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *SecretProcessesorInputConfigSettings) GetApiKeyOk() (*ModelsSecret, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *SecretProcessesorInputConfigSettings) SetApiKey(v ModelsSecret)`

SetApiKey sets ApiKey field to given value.


### GetBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) GetBackfillStartTime() string`

GetBackfillStartTime returns the BackfillStartTime field if non-nil, zero value otherwise.

### GetBackfillStartTimeOk

`func (o *SecretProcessesorInputConfigSettings) GetBackfillStartTimeOk() (*string, bool)`

GetBackfillStartTimeOk returns a tuple with the BackfillStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) SetBackfillStartTime(v string)`

SetBackfillStartTime sets BackfillStartTime field to given value.

### HasBackfillStartTime

`func (o *SecretProcessesorInputConfigSettings) HasBackfillStartTime() bool`

HasBackfillStartTime returns a boolean if a field has been set.

### GetBaseUrl

`func (o *SecretProcessesorInputConfigSettings) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *SecretProcessesorInputConfigSettings) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) GetUseSyntheticData() bool`

GetUseSyntheticData returns the UseSyntheticData field if non-nil, zero value otherwise.

### GetUseSyntheticDataOk

`func (o *SecretProcessesorInputConfigSettings) GetUseSyntheticDataOk() (*bool, bool)`

GetUseSyntheticDataOk returns a tuple with the UseSyntheticData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) SetUseSyntheticData(v bool)`

SetUseSyntheticData sets UseSyntheticData field to given value.

### HasUseSyntheticData

`func (o *SecretProcessesorInputConfigSettings) HasUseSyntheticData() bool`

HasUseSyntheticData returns a boolean if a field has been set.

### GetActionFilter

`func (o *SecretProcessesorInputConfigSettings) GetActionFilter() string`

GetActionFilter returns the ActionFilter field if non-nil, zero value otherwise.

### GetActionFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetActionFilterOk() (*string, bool)`

GetActionFilterOk returns a tuple with the ActionFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionFilter

`func (o *SecretProcessesorInputConfigSettings) SetActionFilter(v string)`

SetActionFilter sets ActionFilter field to given value.

### HasActionFilter

`func (o *SecretProcessesorInputConfigSettings) HasActionFilter() bool`

HasActionFilter returns a boolean if a field has been set.

### GetClientId

`func (o *SecretProcessesorInputConfigSettings) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *SecretProcessesorInputConfigSettings) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *SecretProcessesorInputConfigSettings) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetCloudId

`func (o *SecretProcessesorInputConfigSettings) GetCloudId() string`

GetCloudId returns the CloudId field if non-nil, zero value otherwise.

### GetCloudIdOk

`func (o *SecretProcessesorInputConfigSettings) GetCloudIdOk() (*string, bool)`

GetCloudIdOk returns a tuple with the CloudId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudId

`func (o *SecretProcessesorInputConfigSettings) SetCloudId(v string)`

SetCloudId sets CloudId field to given value.

### HasCloudId

`func (o *SecretProcessesorInputConfigSettings) HasCloudId() bool`

HasCloudId returns a boolean if a field has been set.

### GetRateLimit

`func (o *SecretProcessesorInputConfigSettings) GetRateLimit() ModelsInputRateLimit`

GetRateLimit returns the RateLimit field if non-nil, zero value otherwise.

### GetRateLimitOk

`func (o *SecretProcessesorInputConfigSettings) GetRateLimitOk() (*ModelsInputRateLimit, bool)`

GetRateLimitOk returns a tuple with the RateLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRateLimit

`func (o *SecretProcessesorInputConfigSettings) SetRateLimit(v ModelsInputRateLimit)`

SetRateLimit sets RateLimit field to given value.

### HasRateLimit

`func (o *SecretProcessesorInputConfigSettings) HasRateLimit() bool`

HasRateLimit returns a boolean if a field has been set.

### GetRepositoryId

`func (o *SecretProcessesorInputConfigSettings) GetRepositoryId() string`

GetRepositoryId returns the RepositoryId field if non-nil, zero value otherwise.

### GetRepositoryIdOk

`func (o *SecretProcessesorInputConfigSettings) GetRepositoryIdOk() (*string, bool)`

GetRepositoryIdOk returns a tuple with the RepositoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepositoryId

`func (o *SecretProcessesorInputConfigSettings) SetRepositoryId(v string)`

SetRepositoryId sets RepositoryId field to given value.

### HasRepositoryId

`func (o *SecretProcessesorInputConfigSettings) HasRepositoryId() bool`

HasRepositoryId returns a boolean if a field has been set.

### GetSearch

`func (o *SecretProcessesorInputConfigSettings) GetSearch() string`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *SecretProcessesorInputConfigSettings) GetSearchOk() (*string, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *SecretProcessesorInputConfigSettings) SetSearch(v string)`

SetSearch sets Search field to given value.

### HasSearch

`func (o *SecretProcessesorInputConfigSettings) HasSearch() bool`

HasSearch returns a boolean if a field has been set.

### GetUserTypeFilter

`func (o *SecretProcessesorInputConfigSettings) GetUserTypeFilter() string`

GetUserTypeFilter returns the UserTypeFilter field if non-nil, zero value otherwise.

### GetUserTypeFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetUserTypeFilterOk() (*string, bool)`

GetUserTypeFilterOk returns a tuple with the UserTypeFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserTypeFilter

`func (o *SecretProcessesorInputConfigSettings) SetUserTypeFilter(v string)`

SetUserTypeFilter sets UserTypeFilter field to given value.

### HasUserTypeFilter

`func (o *SecretProcessesorInputConfigSettings) HasUserTypeFilter() bool`

HasUserTypeFilter returns a boolean if a field has been set.

### GetCron

`func (o *SecretProcessesorInputConfigSettings) GetCron() string`

GetCron returns the Cron field if non-nil, zero value otherwise.

### GetCronOk

`func (o *SecretProcessesorInputConfigSettings) GetCronOk() (*string, bool)`

GetCronOk returns a tuple with the Cron field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCron

`func (o *SecretProcessesorInputConfigSettings) SetCron(v string)`

SetCron sets Cron field to given value.


### GetFilterCodeRepoId

`func (o *SecretProcessesorInputConfigSettings) GetFilterCodeRepoId() string`

GetFilterCodeRepoId returns the FilterCodeRepoId field if non-nil, zero value otherwise.

### GetFilterCodeRepoIdOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterCodeRepoIdOk() (*string, bool)`

GetFilterCodeRepoIdOk returns a tuple with the FilterCodeRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterCodeRepoId

`func (o *SecretProcessesorInputConfigSettings) SetFilterCodeRepoId(v string)`

SetFilterCodeRepoId sets FilterCodeRepoId field to given value.

### HasFilterCodeRepoId

`func (o *SecretProcessesorInputConfigSettings) HasFilterCodeRepoId() bool`

HasFilterCodeRepoId returns a boolean if a field has been set.

### GetFilterContainerRepoId

`func (o *SecretProcessesorInputConfigSettings) GetFilterContainerRepoId() string`

GetFilterContainerRepoId returns the FilterContainerRepoId field if non-nil, zero value otherwise.

### GetFilterContainerRepoIdOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterContainerRepoIdOk() (*string, bool)`

GetFilterContainerRepoIdOk returns a tuple with the FilterContainerRepoId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterContainerRepoId

`func (o *SecretProcessesorInputConfigSettings) SetFilterContainerRepoId(v string)`

SetFilterContainerRepoId sets FilterContainerRepoId field to given value.

### HasFilterContainerRepoId

`func (o *SecretProcessesorInputConfigSettings) HasFilterContainerRepoId() bool`

HasFilterContainerRepoId returns a boolean if a field has been set.

### GetFilterIssueType

`func (o *SecretProcessesorInputConfigSettings) GetFilterIssueType() string`

GetFilterIssueType returns the FilterIssueType field if non-nil, zero value otherwise.

### GetFilterIssueTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterIssueTypeOk() (*string, bool)`

GetFilterIssueTypeOk returns a tuple with the FilterIssueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterIssueType

`func (o *SecretProcessesorInputConfigSettings) SetFilterIssueType(v string)`

SetFilterIssueType sets FilterIssueType field to given value.

### HasFilterIssueType

`func (o *SecretProcessesorInputConfigSettings) HasFilterIssueType() bool`

HasFilterIssueType returns a boolean if a field has been set.

### GetFilterLanguage

`func (o *SecretProcessesorInputConfigSettings) GetFilterLanguage() string`

GetFilterLanguage returns the FilterLanguage field if non-nil, zero value otherwise.

### GetFilterLanguageOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterLanguageOk() (*string, bool)`

GetFilterLanguageOk returns a tuple with the FilterLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterLanguage

`func (o *SecretProcessesorInputConfigSettings) SetFilterLanguage(v string)`

SetFilterLanguage sets FilterLanguage field to given value.

### HasFilterLanguage

`func (o *SecretProcessesorInputConfigSettings) HasFilterLanguage() bool`

HasFilterLanguage returns a boolean if a field has been set.

### GetFilterSeverity

`func (o *SecretProcessesorInputConfigSettings) GetFilterSeverity() string`

GetFilterSeverity returns the FilterSeverity field if non-nil, zero value otherwise.

### GetFilterSeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterSeverityOk() (*string, bool)`

GetFilterSeverityOk returns a tuple with the FilterSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterSeverity

`func (o *SecretProcessesorInputConfigSettings) SetFilterSeverity(v string)`

SetFilterSeverity sets FilterSeverity field to given value.

### HasFilterSeverity

`func (o *SecretProcessesorInputConfigSettings) HasFilterSeverity() bool`

HasFilterSeverity returns a boolean if a field has been set.

### GetFilterStatus

`func (o *SecretProcessesorInputConfigSettings) GetFilterStatus() string`

GetFilterStatus returns the FilterStatus field if non-nil, zero value otherwise.

### GetFilterStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterStatusOk() (*string, bool)`

GetFilterStatusOk returns a tuple with the FilterStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterStatus

`func (o *SecretProcessesorInputConfigSettings) SetFilterStatus(v string)`

SetFilterStatus sets FilterStatus field to given value.

### HasFilterStatus

`func (o *SecretProcessesorInputConfigSettings) HasFilterStatus() bool`

HasFilterStatus returns a boolean if a field has been set.

### GetProject

`func (o *SecretProcessesorInputConfigSettings) GetProject() string`

GetProject returns the Project field if non-nil, zero value otherwise.

### GetProjectOk

`func (o *SecretProcessesorInputConfigSettings) GetProjectOk() (*string, bool)`

GetProjectOk returns a tuple with the Project field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProject

`func (o *SecretProcessesorInputConfigSettings) SetProject(v string)`

SetProject sets Project field to given value.


### GetService

`func (o *SecretProcessesorInputConfigSettings) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *SecretProcessesorInputConfigSettings) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *SecretProcessesorInputConfigSettings) SetService(v string)`

SetService sets Service field to given value.


### GetClientSecret

`func (o *SecretProcessesorInputConfigSettings) GetClientSecret() ModelsSecret`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *SecretProcessesorInputConfigSettings) GetClientSecretOk() (*ModelsSecret, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *SecretProcessesorInputConfigSettings) SetClientSecret(v ModelsSecret)`

SetClientSecret sets ClientSecret field to given value.


### GetClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) GetClusterResourceId() string`

GetClusterResourceId returns the ClusterResourceId field if non-nil, zero value otherwise.

### GetClusterResourceIdOk

`func (o *SecretProcessesorInputConfigSettings) GetClusterResourceIdOk() (*string, bool)`

GetClusterResourceIdOk returns a tuple with the ClusterResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) SetClusterResourceId(v string)`

SetClusterResourceId sets ClusterResourceId field to given value.

### HasClusterResourceId

`func (o *SecretProcessesorInputConfigSettings) HasClusterResourceId() bool`

HasClusterResourceId returns a boolean if a field has been set.

### GetLogCategory

`func (o *SecretProcessesorInputConfigSettings) GetLogCategory() string`

GetLogCategory returns the LogCategory field if non-nil, zero value otherwise.

### GetLogCategoryOk

`func (o *SecretProcessesorInputConfigSettings) GetLogCategoryOk() (*string, bool)`

GetLogCategoryOk returns a tuple with the LogCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogCategory

`func (o *SecretProcessesorInputConfigSettings) SetLogCategory(v string)`

SetLogCategory sets LogCategory field to given value.


### GetSource

`func (o *SecretProcessesorInputConfigSettings) GetSource() SnowflakeAuthenticationLogsSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *SecretProcessesorInputConfigSettings) GetSourceOk() (*SnowflakeAuthenticationLogsSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *SecretProcessesorInputConfigSettings) SetSource(v SnowflakeAuthenticationLogsSource)`

SetSource sets Source field to given value.


### GetTenantId

`func (o *SecretProcessesorInputConfigSettings) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *SecretProcessesorInputConfigSettings) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.


### GetTypes

`func (o *SecretProcessesorInputConfigSettings) GetTypes() []string`

GetTypes returns the Types field if non-nil, zero value otherwise.

### GetTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetTypesOk() (*[]string, bool)`

GetTypesOk returns a tuple with the Types field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTypes

`func (o *SecretProcessesorInputConfigSettings) SetTypes(v []string)`

SetTypes sets Types field to given value.

### HasTypes

`func (o *SecretProcessesorInputConfigSettings) HasTypes() bool`

HasTypes returns a boolean if a field has been set.

### GetAuth

`func (o *SecretProcessesorInputConfigSettings) GetAuth() ZendeskAuditLogsAuthConfig`

GetAuth returns the Auth field if non-nil, zero value otherwise.

### GetAuthOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthOk() (*ZendeskAuditLogsAuthConfig, bool)`

GetAuthOk returns a tuple with the Auth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuth

`func (o *SecretProcessesorInputConfigSettings) SetAuth(v ZendeskAuditLogsAuthConfig)`

SetAuth sets Auth field to given value.


### GetAuthUrl

`func (o *SecretProcessesorInputConfigSettings) GetAuthUrl() string`

GetAuthUrl returns the AuthUrl field if non-nil, zero value otherwise.

### GetAuthUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthUrlOk() (*string, bool)`

GetAuthUrlOk returns a tuple with the AuthUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthUrl

`func (o *SecretProcessesorInputConfigSettings) SetAuthUrl(v string)`

SetAuthUrl sets AuthUrl field to given value.

### HasAuthUrl

`func (o *SecretProcessesorInputConfigSettings) HasAuthUrl() bool`

HasAuthUrl returns a boolean if a field has been set.

### GetEventType

`func (o *SecretProcessesorInputConfigSettings) GetEventType() string`

GetEventType returns the EventType field if non-nil, zero value otherwise.

### GetEventTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetEventTypeOk() (*string, bool)`

GetEventTypeOk returns a tuple with the EventType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventType

`func (o *SecretProcessesorInputConfigSettings) SetEventType(v string)`

SetEventType sets EventType field to given value.

### HasEventType

`func (o *SecretProcessesorInputConfigSettings) HasEventType() bool`

HasEventType returns a boolean if a field has been set.

### GetOrganizationIds

`func (o *SecretProcessesorInputConfigSettings) GetOrganizationIds() []string`

GetOrganizationIds returns the OrganizationIds field if non-nil, zero value otherwise.

### GetOrganizationIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetOrganizationIdsOk() (*[]string, bool)`

GetOrganizationIdsOk returns a tuple with the OrganizationIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationIds

`func (o *SecretProcessesorInputConfigSettings) SetOrganizationIds(v []string)`

SetOrganizationIds sets OrganizationIds field to given value.

### HasOrganizationIds

`func (o *SecretProcessesorInputConfigSettings) HasOrganizationIds() bool`

HasOrganizationIds returns a boolean if a field has been set.

### GetIntervalSeconds

`func (o *SecretProcessesorInputConfigSettings) GetIntervalSeconds() int32`

GetIntervalSeconds returns the IntervalSeconds field if non-nil, zero value otherwise.

### GetIntervalSecondsOk

`func (o *SecretProcessesorInputConfigSettings) GetIntervalSecondsOk() (*int32, bool)`

GetIntervalSecondsOk returns a tuple with the IntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntervalSeconds

`func (o *SecretProcessesorInputConfigSettings) SetIntervalSeconds(v int32)`

SetIntervalSeconds sets IntervalSeconds field to given value.

### HasIntervalSeconds

`func (o *SecretProcessesorInputConfigSettings) HasIntervalSeconds() bool`

HasIntervalSeconds returns a boolean if a field has been set.

### GetAuditLogLevel

`func (o *SecretProcessesorInputConfigSettings) GetAuditLogLevel() ArmorcodeAuditLogsAuditLogLevel`

GetAuditLogLevel returns the AuditLogLevel field if non-nil, zero value otherwise.

### GetAuditLogLevelOk

`func (o *SecretProcessesorInputConfigSettings) GetAuditLogLevelOk() (*ArmorcodeAuditLogsAuditLogLevel, bool)`

GetAuditLogLevelOk returns a tuple with the AuditLogLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditLogLevel

`func (o *SecretProcessesorInputConfigSettings) SetAuditLogLevel(v ArmorcodeAuditLogsAuditLogLevel)`

SetAuditLogLevel sets AuditLogLevel field to given value.


### GetEmail

`func (o *SecretProcessesorInputConfigSettings) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *SecretProcessesorInputConfigSettings) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *SecretProcessesorInputConfigSettings) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetAudience

`func (o *SecretProcessesorInputConfigSettings) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *SecretProcessesorInputConfigSettings) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *SecretProcessesorInputConfigSettings) SetAudience(v string)`

SetAudience sets Audience field to given value.


### GetAuthType

`func (o *SecretProcessesorInputConfigSettings) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *SecretProcessesorInputConfigSettings) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetHost

`func (o *SecretProcessesorInputConfigSettings) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *SecretProcessesorInputConfigSettings) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *SecretProcessesorInputConfigSettings) SetHost(v string)`

SetHost sets Host field to given value.


### GetAuthConfig

`func (o *SecretProcessesorInputConfigSettings) GetAuthConfig() RunzeroAuthConfig`

GetAuthConfig returns the AuthConfig field if non-nil, zero value otherwise.

### GetAuthConfigOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthConfigOk() (*RunzeroAuthConfig, bool)`

GetAuthConfigOk returns a tuple with the AuthConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthConfig

`func (o *SecretProcessesorInputConfigSettings) SetAuthConfig(v RunzeroAuthConfig)`

SetAuthConfig sets AuthConfig field to given value.

### HasAuthConfig

`func (o *SecretProcessesorInputConfigSettings) HasAuthConfig() bool`

HasAuthConfig returns a boolean if a field has been set.

### GetRegion

`func (o *SecretProcessesorInputConfigSettings) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *SecretProcessesorInputConfigSettings) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *SecretProcessesorInputConfigSettings) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetResourceTypes

`func (o *SecretProcessesorInputConfigSettings) GetResourceTypes() []string`

GetResourceTypes returns the ResourceTypes field if non-nil, zero value otherwise.

### GetResourceTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceTypesOk() (*[]string, bool)`

GetResourceTypesOk returns a tuple with the ResourceTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceTypes

`func (o *SecretProcessesorInputConfigSettings) SetResourceTypes(v []string)`

SetResourceTypes sets ResourceTypes field to given value.


### GetRoleArn

`func (o *SecretProcessesorInputConfigSettings) GetRoleArn() string`

GetRoleArn returns the RoleArn field if non-nil, zero value otherwise.

### GetRoleArnOk

`func (o *SecretProcessesorInputConfigSettings) GetRoleArnOk() (*string, bool)`

GetRoleArnOk returns a tuple with the RoleArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleArn

`func (o *SecretProcessesorInputConfigSettings) SetRoleArn(v string)`

SetRoleArn sets RoleArn field to given value.

### HasRoleArn

`func (o *SecretProcessesorInputConfigSettings) HasRoleArn() bool`

HasRoleArn returns a boolean if a field has been set.

### GetSeverity

`func (o *SecretProcessesorInputConfigSettings) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *SecretProcessesorInputConfigSettings) SetSeverity(v string)`

SetSeverity sets Severity field to given value.

### HasSeverity

`func (o *SecretProcessesorInputConfigSettings) HasSeverity() bool`

HasSeverity returns a boolean if a field has been set.

### GetAccounts

`func (o *SecretProcessesorInputConfigSettings) GetAccounts() []AwsIamAliasesAccount`

GetAccounts returns the Accounts field if non-nil, zero value otherwise.

### GetAccountsOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountsOk() (*[]AwsIamAliasesAccount, bool)`

GetAccountsOk returns a tuple with the Accounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccounts

`func (o *SecretProcessesorInputConfigSettings) SetAccounts(v []AwsIamAliasesAccount)`

SetAccounts sets Accounts field to given value.

### HasAccounts

`func (o *SecretProcessesorInputConfigSettings) HasAccounts() bool`

HasAccounts returns a boolean if a field has been set.

### GetChildType

`func (o *SecretProcessesorInputConfigSettings) GetChildType() TypesChildType`

GetChildType returns the ChildType field if non-nil, zero value otherwise.

### GetChildTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetChildTypeOk() (*TypesChildType, bool)`

GetChildTypeOk returns a tuple with the ChildType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChildType

`func (o *SecretProcessesorInputConfigSettings) SetChildType(v TypesChildType)`

SetChildType sets ChildType field to given value.

### HasChildType

`func (o *SecretProcessesorInputConfigSettings) HasChildType() bool`

HasChildType returns a boolean if a field has been set.

### GetParentId

`func (o *SecretProcessesorInputConfigSettings) GetParentId() string`

GetParentId returns the ParentId field if non-nil, zero value otherwise.

### GetParentIdOk

`func (o *SecretProcessesorInputConfigSettings) GetParentIdOk() (*string, bool)`

GetParentIdOk returns a tuple with the ParentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentId

`func (o *SecretProcessesorInputConfigSettings) SetParentId(v string)`

SetParentId sets ParentId field to given value.

### HasParentId

`func (o *SecretProcessesorInputConfigSettings) HasParentId() bool`

HasParentId returns a boolean if a field has been set.

### GetBucket

`func (o *SecretProcessesorInputConfigSettings) GetBucket() string`

GetBucket returns the Bucket field if non-nil, zero value otherwise.

### GetBucketOk

`func (o *SecretProcessesorInputConfigSettings) GetBucketOk() (*string, bool)`

GetBucketOk returns a tuple with the Bucket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucket

`func (o *SecretProcessesorInputConfigSettings) SetBucket(v string)`

SetBucket sets Bucket field to given value.


### GetCompression

`func (o *SecretProcessesorInputConfigSettings) GetCompression() string`

GetCompression returns the Compression field if non-nil, zero value otherwise.

### GetCompressionOk

`func (o *SecretProcessesorInputConfigSettings) GetCompressionOk() (*string, bool)`

GetCompressionOk returns a tuple with the Compression field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompression

`func (o *SecretProcessesorInputConfigSettings) SetCompression(v string)`

SetCompression sets Compression field to given value.


### GetFormat

`func (o *SecretProcessesorInputConfigSettings) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *SecretProcessesorInputConfigSettings) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *SecretProcessesorInputConfigSettings) SetFormat(v string)`

SetFormat sets Format field to given value.


### GetKeyFilter

`func (o *SecretProcessesorInputConfigSettings) GetKeyFilter() KeyFilterKeyFilter`

GetKeyFilter returns the KeyFilter field if non-nil, zero value otherwise.

### GetKeyFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetKeyFilterOk() (*KeyFilterKeyFilter, bool)`

GetKeyFilterOk returns a tuple with the KeyFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyFilter

`func (o *SecretProcessesorInputConfigSettings) SetKeyFilter(v KeyFilterKeyFilter)`

SetKeyFilter sets KeyFilter field to given value.

### HasKeyFilter

`func (o *SecretProcessesorInputConfigSettings) HasKeyFilter() bool`

HasKeyFilter returns a boolean if a field has been set.

### GetPartitionFormat

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormat() string`

GetPartitionFormat returns the PartitionFormat field if non-nil, zero value otherwise.

### GetPartitionFormatOk

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatOk() (*string, bool)`

GetPartitionFormatOk returns a tuple with the PartitionFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartitionFormat

`func (o *SecretProcessesorInputConfigSettings) SetPartitionFormat(v string)`

SetPartitionFormat sets PartitionFormat field to given value.


### GetPrefix

`func (o *SecretProcessesorInputConfigSettings) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *SecretProcessesorInputConfigSettings) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *SecretProcessesorInputConfigSettings) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *SecretProcessesorInputConfigSettings) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### GetRecordLocation

`func (o *SecretProcessesorInputConfigSettings) GetRecordLocation() string`

GetRecordLocation returns the RecordLocation field if non-nil, zero value otherwise.

### GetRecordLocationOk

`func (o *SecretProcessesorInputConfigSettings) GetRecordLocationOk() (*string, bool)`

GetRecordLocationOk returns a tuple with the RecordLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordLocation

`func (o *SecretProcessesorInputConfigSettings) SetRecordLocation(v string)`

SetRecordLocation sets RecordLocation field to given value.

### HasRecordLocation

`func (o *SecretProcessesorInputConfigSettings) HasRecordLocation() bool`

HasRecordLocation returns a boolean if a field has been set.

### GetSchema

`func (o *SecretProcessesorInputConfigSettings) GetSchema() string`

GetSchema returns the Schema field if non-nil, zero value otherwise.

### GetSchemaOk

`func (o *SecretProcessesorInputConfigSettings) GetSchemaOk() (*string, bool)`

GetSchemaOk returns a tuple with the Schema field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchema

`func (o *SecretProcessesorInputConfigSettings) SetSchema(v string)`

SetSchema sets Schema field to given value.


### GetDisableBodyInlining

`func (o *SecretProcessesorInputConfigSettings) GetDisableBodyInlining() bool`

GetDisableBodyInlining returns the DisableBodyInlining field if non-nil, zero value otherwise.

### GetDisableBodyInliningOk

`func (o *SecretProcessesorInputConfigSettings) GetDisableBodyInliningOk() (*bool, bool)`

GetDisableBodyInliningOk returns a tuple with the DisableBodyInlining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableBodyInlining

`func (o *SecretProcessesorInputConfigSettings) SetDisableBodyInlining(v bool)`

SetDisableBodyInlining sets DisableBodyInlining field to given value.

### HasDisableBodyInlining

`func (o *SecretProcessesorInputConfigSettings) HasDisableBodyInlining() bool`

HasDisableBodyInlining returns a boolean if a field has been set.

### GetMaxInlineBodyBytes

`func (o *SecretProcessesorInputConfigSettings) GetMaxInlineBodyBytes() int32`

GetMaxInlineBodyBytes returns the MaxInlineBodyBytes field if non-nil, zero value otherwise.

### GetMaxInlineBodyBytesOk

`func (o *SecretProcessesorInputConfigSettings) GetMaxInlineBodyBytesOk() (*int32, bool)`

GetMaxInlineBodyBytesOk returns a tuple with the MaxInlineBodyBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxInlineBodyBytes

`func (o *SecretProcessesorInputConfigSettings) SetMaxInlineBodyBytes(v int32)`

SetMaxInlineBodyBytes sets MaxInlineBodyBytes field to given value.

### HasMaxInlineBodyBytes

`func (o *SecretProcessesorInputConfigSettings) HasMaxInlineBodyBytes() bool`

HasMaxInlineBodyBytes returns a boolean if a field has been set.

### GetQueueUrl

`func (o *SecretProcessesorInputConfigSettings) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *SecretProcessesorInputConfigSettings) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.


### GetUseFips

`func (o *SecretProcessesorInputConfigSettings) GetUseFips() bool`

GetUseFips returns the UseFips field if non-nil, zero value otherwise.

### GetUseFipsOk

`func (o *SecretProcessesorInputConfigSettings) GetUseFipsOk() (*bool, bool)`

GetUseFipsOk returns a tuple with the UseFips field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseFips

`func (o *SecretProcessesorInputConfigSettings) SetUseFips(v bool)`

SetUseFips sets UseFips field to given value.

### HasUseFips

`func (o *SecretProcessesorInputConfigSettings) HasUseFips() bool`

HasUseFips returns a boolean if a field has been set.

### GetUsesSns

`func (o *SecretProcessesorInputConfigSettings) GetUsesSns() bool`

GetUsesSns returns the UsesSns field if non-nil, zero value otherwise.

### GetUsesSnsOk

`func (o *SecretProcessesorInputConfigSettings) GetUsesSnsOk() (*bool, bool)`

GetUsesSnsOk returns a tuple with the UsesSns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsesSns

`func (o *SecretProcessesorInputConfigSettings) SetUsesSns(v bool)`

SetUsesSns sets UsesSns field to given value.

### HasUsesSns

`func (o *SecretProcessesorInputConfigSettings) HasUsesSns() bool`

HasUsesSns returns a boolean if a field has been set.

### GetWithMetadata

`func (o *SecretProcessesorInputConfigSettings) GetWithMetadata() bool`

GetWithMetadata returns the WithMetadata field if non-nil, zero value otherwise.

### GetWithMetadataOk

`func (o *SecretProcessesorInputConfigSettings) GetWithMetadataOk() (*bool, bool)`

GetWithMetadataOk returns a tuple with the WithMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithMetadata

`func (o *SecretProcessesorInputConfigSettings) SetWithMetadata(v bool)`

SetWithMetadata sets WithMetadata field to given value.

### HasWithMetadata

`func (o *SecretProcessesorInputConfigSettings) HasWithMetadata() bool`

HasWithMetadata returns a boolean if a field has been set.

### GetChunkingMode

`func (o *SecretProcessesorInputConfigSettings) GetChunkingMode() AwsSqsS3CloudtrailChunkingMode`

GetChunkingMode returns the ChunkingMode field if non-nil, zero value otherwise.

### GetChunkingModeOk

`func (o *SecretProcessesorInputConfigSettings) GetChunkingModeOk() (*AwsSqsS3CloudtrailChunkingMode, bool)`

GetChunkingModeOk returns a tuple with the ChunkingMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChunkingMode

`func (o *SecretProcessesorInputConfigSettings) SetChunkingMode(v AwsSqsS3CloudtrailChunkingMode)`

SetChunkingMode sets ChunkingMode field to given value.

### HasChunkingMode

`func (o *SecretProcessesorInputConfigSettings) HasChunkingMode() bool`

HasChunkingMode returns a boolean if a field has been set.

### GetExcludeDigestFiles

`func (o *SecretProcessesorInputConfigSettings) GetExcludeDigestFiles() bool`

GetExcludeDigestFiles returns the ExcludeDigestFiles field if non-nil, zero value otherwise.

### GetExcludeDigestFilesOk

`func (o *SecretProcessesorInputConfigSettings) GetExcludeDigestFilesOk() (*bool, bool)`

GetExcludeDigestFilesOk returns a tuple with the ExcludeDigestFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeDigestFiles

`func (o *SecretProcessesorInputConfigSettings) SetExcludeDigestFiles(v bool)`

SetExcludeDigestFiles sets ExcludeDigestFiles field to given value.

### HasExcludeDigestFiles

`func (o *SecretProcessesorInputConfigSettings) HasExcludeDigestFiles() bool`

HasExcludeDigestFiles returns a boolean if a field has been set.

### GetCorrelationId

`func (o *SecretProcessesorInputConfigSettings) GetCorrelationId() string`

GetCorrelationId returns the CorrelationId field if non-nil, zero value otherwise.

### GetCorrelationIdOk

`func (o *SecretProcessesorInputConfigSettings) GetCorrelationIdOk() (*string, bool)`

GetCorrelationIdOk returns a tuple with the CorrelationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCorrelationId

`func (o *SecretProcessesorInputConfigSettings) SetCorrelationId(v string)`

SetCorrelationId sets CorrelationId field to given value.

### HasCorrelationId

`func (o *SecretProcessesorInputConfigSettings) HasCorrelationId() bool`

HasCorrelationId returns a boolean if a field has been set.

### GetResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) GetResourceGroupName() string`

GetResourceGroupName returns the ResourceGroupName field if non-nil, zero value otherwise.

### GetResourceGroupNameOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceGroupNameOk() (*string, bool)`

GetResourceGroupNameOk returns a tuple with the ResourceGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) SetResourceGroupName(v string)`

SetResourceGroupName sets ResourceGroupName field to given value.

### HasResourceGroupName

`func (o *SecretProcessesorInputConfigSettings) HasResourceGroupName() bool`

HasResourceGroupName returns a boolean if a field has been set.

### GetResourceProvider

`func (o *SecretProcessesorInputConfigSettings) GetResourceProvider() string`

GetResourceProvider returns the ResourceProvider field if non-nil, zero value otherwise.

### GetResourceProviderOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceProviderOk() (*string, bool)`

GetResourceProviderOk returns a tuple with the ResourceProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceProvider

`func (o *SecretProcessesorInputConfigSettings) SetResourceProvider(v string)`

SetResourceProvider sets ResourceProvider field to given value.

### HasResourceProvider

`func (o *SecretProcessesorInputConfigSettings) HasResourceProvider() bool`

HasResourceProvider returns a boolean if a field has been set.

### GetResourceUri

`func (o *SecretProcessesorInputConfigSettings) GetResourceUri() string`

GetResourceUri returns the ResourceUri field if non-nil, zero value otherwise.

### GetResourceUriOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceUriOk() (*string, bool)`

GetResourceUriOk returns a tuple with the ResourceUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceUri

`func (o *SecretProcessesorInputConfigSettings) SetResourceUri(v string)`

SetResourceUri sets ResourceUri field to given value.

### HasResourceUri

`func (o *SecretProcessesorInputConfigSettings) HasResourceUri() bool`

HasResourceUri returns a boolean if a field has been set.

### GetSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) GetSubscriptionId() string`

GetSubscriptionId returns the SubscriptionId field if non-nil, zero value otherwise.

### GetSubscriptionIdOk

`func (o *SecretProcessesorInputConfigSettings) GetSubscriptionIdOk() (*string, bool)`

GetSubscriptionIdOk returns a tuple with the SubscriptionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) SetSubscriptionId(v string)`

SetSubscriptionId sets SubscriptionId field to given value.

### HasSubscriptionId

`func (o *SecretProcessesorInputConfigSettings) HasSubscriptionId() bool`

HasSubscriptionId returns a boolean if a field has been set.

### GetAccountUrl

`func (o *SecretProcessesorInputConfigSettings) GetAccountUrl() string`

GetAccountUrl returns the AccountUrl field if non-nil, zero value otherwise.

### GetAccountUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountUrlOk() (*string, bool)`

GetAccountUrlOk returns a tuple with the AccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountUrl

`func (o *SecretProcessesorInputConfigSettings) SetAccountUrl(v string)`

SetAccountUrl sets AccountUrl field to given value.

### HasAccountUrl

`func (o *SecretProcessesorInputConfigSettings) HasAccountUrl() bool`

HasAccountUrl returns a boolean if a field has been set.

### GetContainer

`func (o *SecretProcessesorInputConfigSettings) GetContainer() string`

GetContainer returns the Container field if non-nil, zero value otherwise.

### GetContainerOk

`func (o *SecretProcessesorInputConfigSettings) GetContainerOk() (*string, bool)`

GetContainerOk returns a tuple with the Container field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainer

`func (o *SecretProcessesorInputConfigSettings) SetContainer(v string)`

SetContainer sets Container field to given value.

### HasContainer

`func (o *SecretProcessesorInputConfigSettings) HasContainer() bool`

HasContainer returns a boolean if a field has been set.

### GetPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatTemplate() string`

GetPartitionFormatTemplate returns the PartitionFormatTemplate field if non-nil, zero value otherwise.

### GetPartitionFormatTemplateOk

`func (o *SecretProcessesorInputConfigSettings) GetPartitionFormatTemplateOk() (*string, bool)`

GetPartitionFormatTemplateOk returns a tuple with the PartitionFormatTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) SetPartitionFormatTemplate(v string)`

SetPartitionFormatTemplate sets PartitionFormatTemplate field to given value.

### HasPartitionFormatTemplate

`func (o *SecretProcessesorInputConfigSettings) HasPartitionFormatTemplate() bool`

HasPartitionFormatTemplate returns a boolean if a field has been set.

### GetConsumerGroup

`func (o *SecretProcessesorInputConfigSettings) GetConsumerGroup() string`

GetConsumerGroup returns the ConsumerGroup field if non-nil, zero value otherwise.

### GetConsumerGroupOk

`func (o *SecretProcessesorInputConfigSettings) GetConsumerGroupOk() (*string, bool)`

GetConsumerGroupOk returns a tuple with the ConsumerGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsumerGroup

`func (o *SecretProcessesorInputConfigSettings) SetConsumerGroup(v string)`

SetConsumerGroup sets ConsumerGroup field to given value.


### GetEventHubName

`func (o *SecretProcessesorInputConfigSettings) GetEventHubName() string`

GetEventHubName returns the EventHubName field if non-nil, zero value otherwise.

### GetEventHubNameOk

`func (o *SecretProcessesorInputConfigSettings) GetEventHubNameOk() (*string, bool)`

GetEventHubNameOk returns a tuple with the EventHubName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventHubName

`func (o *SecretProcessesorInputConfigSettings) SetEventHubName(v string)`

SetEventHubName sets EventHubName field to given value.

### HasEventHubName

`func (o *SecretProcessesorInputConfigSettings) HasEventHubName() bool`

HasEventHubName returns a boolean if a field has been set.

### GetEventHubNamespace

`func (o *SecretProcessesorInputConfigSettings) GetEventHubNamespace() string`

GetEventHubNamespace returns the EventHubNamespace field if non-nil, zero value otherwise.

### GetEventHubNamespaceOk

`func (o *SecretProcessesorInputConfigSettings) GetEventHubNamespaceOk() (*string, bool)`

GetEventHubNamespaceOk returns a tuple with the EventHubNamespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventHubNamespace

`func (o *SecretProcessesorInputConfigSettings) SetEventHubNamespace(v string)`

SetEventHubNamespace sets EventHubNamespace field to given value.

### HasEventHubNamespace

`func (o *SecretProcessesorInputConfigSettings) HasEventHubNamespace() bool`

HasEventHubNamespace returns a boolean if a field has been set.

### GetLookbackDuration

`func (o *SecretProcessesorInputConfigSettings) GetLookbackDuration() string`

GetLookbackDuration returns the LookbackDuration field if non-nil, zero value otherwise.

### GetLookbackDurationOk

`func (o *SecretProcessesorInputConfigSettings) GetLookbackDurationOk() (*string, bool)`

GetLookbackDurationOk returns a tuple with the LookbackDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLookbackDuration

`func (o *SecretProcessesorInputConfigSettings) SetLookbackDuration(v string)`

SetLookbackDuration sets LookbackDuration field to given value.

### HasLookbackDuration

`func (o *SecretProcessesorInputConfigSettings) HasLookbackDuration() bool`

HasLookbackDuration returns a boolean if a field has been set.

### GetStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) GetStorageAccountUrl() string`

GetStorageAccountUrl returns the StorageAccountUrl field if non-nil, zero value otherwise.

### GetStorageAccountUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetStorageAccountUrlOk() (*string, bool)`

GetStorageAccountUrlOk returns a tuple with the StorageAccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) SetStorageAccountUrl(v string)`

SetStorageAccountUrl sets StorageAccountUrl field to given value.

### HasStorageAccountUrl

`func (o *SecretProcessesorInputConfigSettings) HasStorageAccountUrl() bool`

HasStorageAccountUrl returns a boolean if a field has been set.

### GetVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) GetVirtualNetworkName() string`

GetVirtualNetworkName returns the VirtualNetworkName field if non-nil, zero value otherwise.

### GetVirtualNetworkNameOk

`func (o *SecretProcessesorInputConfigSettings) GetVirtualNetworkNameOk() (*string, bool)`

GetVirtualNetworkNameOk returns a tuple with the VirtualNetworkName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) SetVirtualNetworkName(v string)`

SetVirtualNetworkName sets VirtualNetworkName field to given value.

### HasVirtualNetworkName

`func (o *SecretProcessesorInputConfigSettings) HasVirtualNetworkName() bool`

HasVirtualNetworkName returns a boolean if a field has been set.

### GetIngestionLagSeconds

`func (o *SecretProcessesorInputConfigSettings) GetIngestionLagSeconds() int32`

GetIngestionLagSeconds returns the IngestionLagSeconds field if non-nil, zero value otherwise.

### GetIngestionLagSecondsOk

`func (o *SecretProcessesorInputConfigSettings) GetIngestionLagSecondsOk() (*int32, bool)`

GetIngestionLagSecondsOk returns a tuple with the IngestionLagSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionLagSeconds

`func (o *SecretProcessesorInputConfigSettings) SetIngestionLagSeconds(v int32)`

SetIngestionLagSeconds sets IngestionLagSeconds field to given value.

### HasIngestionLagSeconds

`func (o *SecretProcessesorInputConfigSettings) HasIngestionLagSeconds() bool`

HasIngestionLagSeconds returns a boolean if a field has been set.

### GetLogGroupName

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupName() string`

GetLogGroupName returns the LogGroupName field if non-nil, zero value otherwise.

### GetLogGroupNameOk

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupNameOk() (*string, bool)`

GetLogGroupNameOk returns a tuple with the LogGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupName

`func (o *SecretProcessesorInputConfigSettings) SetLogGroupName(v string)`

SetLogGroupName sets LogGroupName field to given value.

### HasLogGroupName

`func (o *SecretProcessesorInputConfigSettings) HasLogGroupName() bool`

HasLogGroupName returns a boolean if a field has been set.

### GetDataset

`func (o *SecretProcessesorInputConfigSettings) GetDataset() string`

GetDataset returns the Dataset field if non-nil, zero value otherwise.

### GetDatasetOk

`func (o *SecretProcessesorInputConfigSettings) GetDatasetOk() (*string, bool)`

GetDatasetOk returns a tuple with the Dataset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataset

`func (o *SecretProcessesorInputConfigSettings) SetDataset(v string)`

SetDataset sets Dataset field to given value.

### HasDataset

`func (o *SecretProcessesorInputConfigSettings) HasDataset() bool`

HasDataset returns a boolean if a field has been set.

### GetQuery

`func (o *SecretProcessesorInputConfigSettings) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *SecretProcessesorInputConfigSettings) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *SecretProcessesorInputConfigSettings) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetTable

`func (o *SecretProcessesorInputConfigSettings) GetTable() string`

GetTable returns the Table field if non-nil, zero value otherwise.

### GetTableOk

`func (o *SecretProcessesorInputConfigSettings) GetTableOk() (*string, bool)`

GetTableOk returns a tuple with the Table field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTable

`func (o *SecretProcessesorInputConfigSettings) SetTable(v string)`

SetTable sets Table field to given value.

### HasTable

`func (o *SecretProcessesorInputConfigSettings) HasTable() bool`

HasTable returns a boolean if a field has been set.

### GetTimestampColumn

`func (o *SecretProcessesorInputConfigSettings) GetTimestampColumn() string`

GetTimestampColumn returns the TimestampColumn field if non-nil, zero value otherwise.

### GetTimestampColumnOk

`func (o *SecretProcessesorInputConfigSettings) GetTimestampColumnOk() (*string, bool)`

GetTimestampColumnOk returns a tuple with the TimestampColumn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestampColumn

`func (o *SecretProcessesorInputConfigSettings) SetTimestampColumn(v string)`

SetTimestampColumn sets TimestampColumn field to given value.


### GetImportHistoricalData

`func (o *SecretProcessesorInputConfigSettings) GetImportHistoricalData() bool`

GetImportHistoricalData returns the ImportHistoricalData field if non-nil, zero value otherwise.

### GetImportHistoricalDataOk

`func (o *SecretProcessesorInputConfigSettings) GetImportHistoricalDataOk() (*bool, bool)`

GetImportHistoricalDataOk returns a tuple with the ImportHistoricalData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImportHistoricalData

`func (o *SecretProcessesorInputConfigSettings) SetImportHistoricalData(v bool)`

SetImportHistoricalData sets ImportHistoricalData field to given value.

### HasImportHistoricalData

`func (o *SecretProcessesorInputConfigSettings) HasImportHistoricalData() bool`

HasImportHistoricalData returns a boolean if a field has been set.

### GetFilterTerm

`func (o *SecretProcessesorInputConfigSettings) GetFilterTerm() string`

GetFilterTerm returns the FilterTerm field if non-nil, zero value otherwise.

### GetFilterTermOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterTermOk() (*string, bool)`

GetFilterTermOk returns a tuple with the FilterTerm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterTerm

`func (o *SecretProcessesorInputConfigSettings) SetFilterTerm(v string)`

SetFilterTerm sets FilterTerm field to given value.

### HasFilterTerm

`func (o *SecretProcessesorInputConfigSettings) HasFilterTerm() bool`

HasFilterTerm returns a boolean if a field has been set.

### GetOrganizationId

`func (o *SecretProcessesorInputConfigSettings) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *SecretProcessesorInputConfigSettings) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *SecretProcessesorInputConfigSettings) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetHostname

`func (o *SecretProcessesorInputConfigSettings) GetHostname() string`

GetHostname returns the Hostname field if non-nil, zero value otherwise.

### GetHostnameOk

`func (o *SecretProcessesorInputConfigSettings) GetHostnameOk() (*string, bool)`

GetHostnameOk returns a tuple with the Hostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostname

`func (o *SecretProcessesorInputConfigSettings) SetHostname(v string)`

SetHostname sets Hostname field to given value.

### HasHostname

`func (o *SecretProcessesorInputConfigSettings) HasHostname() bool`

HasHostname returns a boolean if a field has been set.

### GetOrgSlug

`func (o *SecretProcessesorInputConfigSettings) GetOrgSlug() string`

GetOrgSlug returns the OrgSlug field if non-nil, zero value otherwise.

### GetOrgSlugOk

`func (o *SecretProcessesorInputConfigSettings) GetOrgSlugOk() (*string, bool)`

GetOrgSlugOk returns a tuple with the OrgSlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgSlug

`func (o *SecretProcessesorInputConfigSettings) SetOrgSlug(v string)`

SetOrgSlug sets OrgSlug field to given value.


### GetEnablePagination

`func (o *SecretProcessesorInputConfigSettings) GetEnablePagination() bool`

GetEnablePagination returns the EnablePagination field if non-nil, zero value otherwise.

### GetEnablePaginationOk

`func (o *SecretProcessesorInputConfigSettings) GetEnablePaginationOk() (*bool, bool)`

GetEnablePaginationOk returns a tuple with the EnablePagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnablePagination

`func (o *SecretProcessesorInputConfigSettings) SetEnablePagination(v bool)`

SetEnablePagination sets EnablePagination field to given value.

### HasEnablePagination

`func (o *SecretProcessesorInputConfigSettings) HasEnablePagination() bool`

HasEnablePagination returns a boolean if a field has been set.

### GetGraphqlQuery

`func (o *SecretProcessesorInputConfigSettings) GetGraphqlQuery() string`

GetGraphqlQuery returns the GraphqlQuery field if non-nil, zero value otherwise.

### GetGraphqlQueryOk

`func (o *SecretProcessesorInputConfigSettings) GetGraphqlQueryOk() (*string, bool)`

GetGraphqlQueryOk returns a tuple with the GraphqlQuery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraphqlQuery

`func (o *SecretProcessesorInputConfigSettings) SetGraphqlQuery(v string)`

SetGraphqlQuery sets GraphqlQuery field to given value.

### HasGraphqlQuery

`func (o *SecretProcessesorInputConfigSettings) HasGraphqlQuery() bool`

HasGraphqlQuery returns a boolean if a field has been set.

### GetHasNextPagePath

`func (o *SecretProcessesorInputConfigSettings) GetHasNextPagePath() string`

GetHasNextPagePath returns the HasNextPagePath field if non-nil, zero value otherwise.

### GetHasNextPagePathOk

`func (o *SecretProcessesorInputConfigSettings) GetHasNextPagePathOk() (*string, bool)`

GetHasNextPagePathOk returns a tuple with the HasNextPagePath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNextPagePath

`func (o *SecretProcessesorInputConfigSettings) SetHasNextPagePath(v string)`

SetHasNextPagePath sets HasNextPagePath field to given value.

### HasHasNextPagePath

`func (o *SecretProcessesorInputConfigSettings) HasHasNextPagePath() bool`

HasHasNextPagePath returns a boolean if a field has been set.

### GetPaginationCursorPath

`func (o *SecretProcessesorInputConfigSettings) GetPaginationCursorPath() string`

GetPaginationCursorPath returns the PaginationCursorPath field if non-nil, zero value otherwise.

### GetPaginationCursorPathOk

`func (o *SecretProcessesorInputConfigSettings) GetPaginationCursorPathOk() (*string, bool)`

GetPaginationCursorPathOk returns a tuple with the PaginationCursorPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaginationCursorPath

`func (o *SecretProcessesorInputConfigSettings) SetPaginationCursorPath(v string)`

SetPaginationCursorPath sets PaginationCursorPath field to given value.

### HasPaginationCursorPath

`func (o *SecretProcessesorInputConfigSettings) HasPaginationCursorPath() bool`

HasPaginationCursorPath returns a boolean if a field has been set.

### GetVariables

`func (o *SecretProcessesorInputConfigSettings) GetVariables() []MonadGraphqlInputVariable`

GetVariables returns the Variables field if non-nil, zero value otherwise.

### GetVariablesOk

`func (o *SecretProcessesorInputConfigSettings) GetVariablesOk() (*[]MonadGraphqlInputVariable, bool)`

GetVariablesOk returns a tuple with the Variables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariables

`func (o *SecretProcessesorInputConfigSettings) SetVariables(v []MonadGraphqlInputVariable)`

SetVariables sets Variables field to given value.

### HasVariables

`func (o *SecretProcessesorInputConfigSettings) HasVariables() bool`

HasVariables returns a boolean if a field has been set.

### GetAccountId

`func (o *SecretProcessesorInputConfigSettings) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *SecretProcessesorInputConfigSettings) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### GetAssetTypes

`func (o *SecretProcessesorInputConfigSettings) GetAssetTypes() []WizAssetType`

GetAssetTypes returns the AssetTypes field if non-nil, zero value otherwise.

### GetAssetTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetAssetTypesOk() (*[]WizAssetType, bool)`

GetAssetTypesOk returns a tuple with the AssetTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetTypes

`func (o *SecretProcessesorInputConfigSettings) SetAssetTypes(v []WizAssetType)`

SetAssetTypes sets AssetTypes field to given value.


### GetResourceNames

`func (o *SecretProcessesorInputConfigSettings) GetResourceNames() []string`

GetResourceNames returns the ResourceNames field if non-nil, zero value otherwise.

### GetResourceNamesOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceNamesOk() (*[]string, bool)`

GetResourceNamesOk returns a tuple with the ResourceNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceNames

`func (o *SecretProcessesorInputConfigSettings) SetResourceNames(v []string)`

SetResourceNames sets ResourceNames field to given value.

### HasResourceNames

`func (o *SecretProcessesorInputConfigSettings) HasResourceNames() bool`

HasResourceNames returns a boolean if a field has been set.

### GetEndpointUrl

`func (o *SecretProcessesorInputConfigSettings) GetEndpointUrl() string`

GetEndpointUrl returns the EndpointUrl field if non-nil, zero value otherwise.

### GetEndpointUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetEndpointUrlOk() (*string, bool)`

GetEndpointUrlOk returns a tuple with the EndpointUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpointUrl

`func (o *SecretProcessesorInputConfigSettings) SetEndpointUrl(v string)`

SetEndpointUrl sets EndpointUrl field to given value.


### GetResult

`func (o *SecretProcessesorInputConfigSettings) GetResult() []WizResult`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *SecretProcessesorInputConfigSettings) GetResultOk() (*[]WizResult, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *SecretProcessesorInputConfigSettings) SetResult(v []WizResult)`

SetResult sets Result field to given value.

### HasResult

`func (o *SecretProcessesorInputConfigSettings) HasResult() bool`

HasResult returns a boolean if a field has been set.

### GetStatus

`func (o *SecretProcessesorInputConfigSettings) GetStatus() []WizStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetStatusOk() (*[]WizStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SecretProcessesorInputConfigSettings) SetStatus(v []WizStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *SecretProcessesorInputConfigSettings) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetEnableProtoPayloadParsing

`func (o *SecretProcessesorInputConfigSettings) GetEnableProtoPayloadParsing() bool`

GetEnableProtoPayloadParsing returns the EnableProtoPayloadParsing field if non-nil, zero value otherwise.

### GetEnableProtoPayloadParsingOk

`func (o *SecretProcessesorInputConfigSettings) GetEnableProtoPayloadParsingOk() (*bool, bool)`

GetEnableProtoPayloadParsingOk returns a tuple with the EnableProtoPayloadParsing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableProtoPayloadParsing

`func (o *SecretProcessesorInputConfigSettings) SetEnableProtoPayloadParsing(v bool)`

SetEnableProtoPayloadParsing sets EnableProtoPayloadParsing field to given value.

### HasEnableProtoPayloadParsing

`func (o *SecretProcessesorInputConfigSettings) HasEnableProtoPayloadParsing() bool`

HasEnableProtoPayloadParsing returns a boolean if a field has been set.

### GetFilter

`func (o *SecretProcessesorInputConfigSettings) GetFilter() CognitoUsersFilter`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterOk() (*CognitoUsersFilter, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *SecretProcessesorInputConfigSettings) SetFilter(v CognitoUsersFilter)`

SetFilter sets Filter field to given value.

### HasFilter

`func (o *SecretProcessesorInputConfigSettings) HasFilter() bool`

HasFilter returns a boolean if a field has been set.

### GetCloudPlatform

`func (o *SecretProcessesorInputConfigSettings) GetCloudPlatform() []WizCloudPlatform`

GetCloudPlatform returns the CloudPlatform field if non-nil, zero value otherwise.

### GetCloudPlatformOk

`func (o *SecretProcessesorInputConfigSettings) GetCloudPlatformOk() (*[]WizCloudPlatform, bool)`

GetCloudPlatformOk returns a tuple with the CloudPlatform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudPlatform

`func (o *SecretProcessesorInputConfigSettings) SetCloudPlatform(v []WizCloudPlatform)`

SetCloudPlatform sets CloudPlatform field to given value.

### HasCloudPlatform

`func (o *SecretProcessesorInputConfigSettings) HasCloudPlatform() bool`

HasCloudPlatform returns a boolean if a field has been set.

### GetEntityType

`func (o *SecretProcessesorInputConfigSettings) GetEntityType() []WizEntityType`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetEntityTypeOk() (*[]WizEntityType, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *SecretProcessesorInputConfigSettings) SetEntityType(v []WizEntityType)`

SetEntityType sets EntityType field to given value.


### GetFullSnapshot

`func (o *SecretProcessesorInputConfigSettings) GetFullSnapshot() bool`

GetFullSnapshot returns the FullSnapshot field if non-nil, zero value otherwise.

### GetFullSnapshotOk

`func (o *SecretProcessesorInputConfigSettings) GetFullSnapshotOk() (*bool, bool)`

GetFullSnapshotOk returns a tuple with the FullSnapshot field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFullSnapshot

`func (o *SecretProcessesorInputConfigSettings) SetFullSnapshot(v bool)`

SetFullSnapshot sets FullSnapshot field to given value.

### HasFullSnapshot

`func (o *SecretProcessesorInputConfigSettings) HasFullSnapshot() bool`

HasFullSnapshot returns a boolean if a field has been set.

### GetInterval

`func (o *SecretProcessesorInputConfigSettings) GetInterval() int32`

GetInterval returns the Interval field if non-nil, zero value otherwise.

### GetIntervalOk

`func (o *SecretProcessesorInputConfigSettings) GetIntervalOk() (*int32, bool)`

GetIntervalOk returns a tuple with the Interval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterval

`func (o *SecretProcessesorInputConfigSettings) SetInterval(v int32)`

SetInterval sets Interval field to given value.

### HasInterval

`func (o *SecretProcessesorInputConfigSettings) HasInterval() bool`

HasInterval returns a boolean if a field has been set.

### GetIdentityProviders

`func (o *SecretProcessesorInputConfigSettings) GetIdentityProviders() []string`

GetIdentityProviders returns the IdentityProviders field if non-nil, zero value otherwise.

### GetIdentityProvidersOk

`func (o *SecretProcessesorInputConfigSettings) GetIdentityProvidersOk() (*[]string, bool)`

GetIdentityProvidersOk returns a tuple with the IdentityProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityProviders

`func (o *SecretProcessesorInputConfigSettings) SetIdentityProviders(v []string)`

SetIdentityProviders sets IdentityProviders field to given value.

### HasIdentityProviders

`func (o *SecretProcessesorInputConfigSettings) HasIdentityProviders() bool`

HasIdentityProviders returns a boolean if a field has been set.

### GetZoneIds

`func (o *SecretProcessesorInputConfigSettings) GetZoneIds() []string`

GetZoneIds returns the ZoneIds field if non-nil, zero value otherwise.

### GetZoneIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetZoneIdsOk() (*[]string, bool)`

GetZoneIdsOk returns a tuple with the ZoneIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZoneIds

`func (o *SecretProcessesorInputConfigSettings) SetZoneIds(v []string)`

SetZoneIds sets ZoneIds field to given value.

### HasZoneIds

`func (o *SecretProcessesorInputConfigSettings) HasZoneIds() bool`

HasZoneIds returns a boolean if a field has been set.

### GetIncludeBotFields

`func (o *SecretProcessesorInputConfigSettings) GetIncludeBotFields() bool`

GetIncludeBotFields returns the IncludeBotFields field if non-nil, zero value otherwise.

### GetIncludeBotFieldsOk

`func (o *SecretProcessesorInputConfigSettings) GetIncludeBotFieldsOk() (*bool, bool)`

GetIncludeBotFieldsOk returns a tuple with the IncludeBotFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeBotFields

`func (o *SecretProcessesorInputConfigSettings) SetIncludeBotFields(v bool)`

SetIncludeBotFields sets IncludeBotFields field to given value.

### HasIncludeBotFields

`func (o *SecretProcessesorInputConfigSettings) HasIncludeBotFields() bool`

HasIncludeBotFields returns a boolean if a field has been set.

### GetZoneId

`func (o *SecretProcessesorInputConfigSettings) GetZoneId() string`

GetZoneId returns the ZoneId field if non-nil, zero value otherwise.

### GetZoneIdOk

`func (o *SecretProcessesorInputConfigSettings) GetZoneIdOk() (*string, bool)`

GetZoneIdOk returns a tuple with the ZoneId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZoneId

`func (o *SecretProcessesorInputConfigSettings) SetZoneId(v string)`

SetZoneId sets ZoneId field to given value.

### HasZoneId

`func (o *SecretProcessesorInputConfigSettings) HasZoneId() bool`

HasZoneId returns a boolean if a field has been set.

### GetFields

`func (o *SecretProcessesorInputConfigSettings) GetFields() []string`

GetFields returns the Fields field if non-nil, zero value otherwise.

### GetFieldsOk

`func (o *SecretProcessesorInputConfigSettings) GetFieldsOk() (*[]string, bool)`

GetFieldsOk returns a tuple with the Fields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFields

`func (o *SecretProcessesorInputConfigSettings) SetFields(v []string)`

SetFields sets Fields field to given value.

### HasFields

`func (o *SecretProcessesorInputConfigSettings) HasFields() bool`

HasFields returns a boolean if a field has been set.

### GetExcludeCdnCgi

`func (o *SecretProcessesorInputConfigSettings) GetExcludeCdnCgi() bool`

GetExcludeCdnCgi returns the ExcludeCdnCgi field if non-nil, zero value otherwise.

### GetExcludeCdnCgiOk

`func (o *SecretProcessesorInputConfigSettings) GetExcludeCdnCgiOk() (*bool, bool)`

GetExcludeCdnCgiOk returns a tuple with the ExcludeCdnCgi field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeCdnCgi

`func (o *SecretProcessesorInputConfigSettings) SetExcludeCdnCgi(v bool)`

SetExcludeCdnCgi sets ExcludeCdnCgi field to given value.

### HasExcludeCdnCgi

`func (o *SecretProcessesorInputConfigSettings) HasExcludeCdnCgi() bool`

HasExcludeCdnCgi returns a boolean if a field has been set.

### GetExcludeIssueType

`func (o *SecretProcessesorInputConfigSettings) GetExcludeIssueType() []string`

GetExcludeIssueType returns the ExcludeIssueType field if non-nil, zero value otherwise.

### GetExcludeIssueTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetExcludeIssueTypeOk() (*[]string, bool)`

GetExcludeIssueTypeOk returns a tuple with the ExcludeIssueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeIssueType

`func (o *SecretProcessesorInputConfigSettings) SetExcludeIssueType(v []string)`

SetExcludeIssueType sets ExcludeIssueType field to given value.

### HasExcludeIssueType

`func (o *SecretProcessesorInputConfigSettings) HasExcludeIssueType() bool`

HasExcludeIssueType returns a boolean if a field has been set.

### GetExcludeSeverity

`func (o *SecretProcessesorInputConfigSettings) GetExcludeSeverity() []string`

GetExcludeSeverity returns the ExcludeSeverity field if non-nil, zero value otherwise.

### GetExcludeSeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetExcludeSeverityOk() (*[]string, bool)`

GetExcludeSeverityOk returns a tuple with the ExcludeSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeSeverity

`func (o *SecretProcessesorInputConfigSettings) SetExcludeSeverity(v []string)`

SetExcludeSeverity sets ExcludeSeverity field to given value.

### HasExcludeSeverity

`func (o *SecretProcessesorInputConfigSettings) HasExcludeSeverity() bool`

HasExcludeSeverity returns a boolean if a field has been set.

### GetIssueType

`func (o *SecretProcessesorInputConfigSettings) GetIssueType() string`

GetIssueType returns the IssueType field if non-nil, zero value otherwise.

### GetIssueTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetIssueTypeOk() (*string, bool)`

GetIssueTypeOk returns a tuple with the IssueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueType

`func (o *SecretProcessesorInputConfigSettings) SetIssueType(v string)`

SetIssueType sets IssueType field to given value.

### HasIssueType

`func (o *SecretProcessesorInputConfigSettings) HasIssueType() bool`

HasIssueType returns a boolean if a field has been set.

### GetFilterMyScans

`func (o *SecretProcessesorInputConfigSettings) GetFilterMyScans() bool`

GetFilterMyScans returns the FilterMyScans field if non-nil, zero value otherwise.

### GetFilterMyScansOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterMyScansOk() (*bool, bool)`

GetFilterMyScansOk returns a tuple with the FilterMyScans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterMyScans

`func (o *SecretProcessesorInputConfigSettings) SetFilterMyScans(v bool)`

SetFilterMyScans sets FilterMyScans field to given value.

### HasFilterMyScans

`func (o *SecretProcessesorInputConfigSettings) HasFilterMyScans() bool`

HasFilterMyScans returns a boolean if a field has been set.

### GetOrganization

`func (o *SecretProcessesorInputConfigSettings) GetOrganization() string`

GetOrganization returns the Organization field if non-nil, zero value otherwise.

### GetOrganizationOk

`func (o *SecretProcessesorInputConfigSettings) GetOrganizationOk() (*string, bool)`

GetOrganizationOk returns a tuple with the Organization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganization

`func (o *SecretProcessesorInputConfigSettings) SetOrganization(v string)`

SetOrganization sets Organization field to given value.

### HasOrganization

`func (o *SecretProcessesorInputConfigSettings) HasOrganization() bool`

HasOrganization returns a boolean if a field has been set.

### GetBackfillEndTime

`func (o *SecretProcessesorInputConfigSettings) GetBackfillEndTime() string`

GetBackfillEndTime returns the BackfillEndTime field if non-nil, zero value otherwise.

### GetBackfillEndTimeOk

`func (o *SecretProcessesorInputConfigSettings) GetBackfillEndTimeOk() (*string, bool)`

GetBackfillEndTimeOk returns a tuple with the BackfillEndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackfillEndTime

`func (o *SecretProcessesorInputConfigSettings) SetBackfillEndTime(v string)`

SetBackfillEndTime sets BackfillEndTime field to given value.

### HasBackfillEndTime

`func (o *SecretProcessesorInputConfigSettings) HasBackfillEndTime() bool`

HasBackfillEndTime returns a boolean if a field has been set.

### GetLogGroupNamePrefix

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupNamePrefix() string`

GetLogGroupNamePrefix returns the LogGroupNamePrefix field if non-nil, zero value otherwise.

### GetLogGroupNamePrefixOk

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupNamePrefixOk() (*string, bool)`

GetLogGroupNamePrefixOk returns a tuple with the LogGroupNamePrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupNamePrefix

`func (o *SecretProcessesorInputConfigSettings) SetLogGroupNamePrefix(v string)`

SetLogGroupNamePrefix sets LogGroupNamePrefix field to given value.

### HasLogGroupNamePrefix

`func (o *SecretProcessesorInputConfigSettings) HasLogGroupNamePrefix() bool`

HasLogGroupNamePrefix returns a boolean if a field has been set.

### GetAlertStatus

`func (o *SecretProcessesorInputConfigSettings) GetAlertStatus() string`

GetAlertStatus returns the AlertStatus field if non-nil, zero value otherwise.

### GetAlertStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetAlertStatusOk() (*string, bool)`

GetAlertStatusOk returns a tuple with the AlertStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertStatus

`func (o *SecretProcessesorInputConfigSettings) SetAlertStatus(v string)`

SetAlertStatus sets AlertStatus field to given value.

### HasAlertStatus

`func (o *SecretProcessesorInputConfigSettings) HasAlertStatus() bool`

HasAlertStatus returns a boolean if a field has been set.

### GetParentEntityId

`func (o *SecretProcessesorInputConfigSettings) GetParentEntityId() string`

GetParentEntityId returns the ParentEntityId field if non-nil, zero value otherwise.

### GetParentEntityIdOk

`func (o *SecretProcessesorInputConfigSettings) GetParentEntityIdOk() (*string, bool)`

GetParentEntityIdOk returns a tuple with the ParentEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentEntityId

`func (o *SecretProcessesorInputConfigSettings) SetParentEntityId(v string)`

SetParentEntityId sets ParentEntityId field to given value.

### HasParentEntityId

`func (o *SecretProcessesorInputConfigSettings) HasParentEntityId() bool`

HasParentEntityId returns a boolean if a field has been set.

### GetParentEntityType

`func (o *SecretProcessesorInputConfigSettings) GetParentEntityType() string`

GetParentEntityType returns the ParentEntityType field if non-nil, zero value otherwise.

### GetParentEntityTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetParentEntityTypeOk() (*string, bool)`

GetParentEntityTypeOk returns a tuple with the ParentEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentEntityType

`func (o *SecretProcessesorInputConfigSettings) SetParentEntityType(v string)`

SetParentEntityType sets ParentEntityType field to given value.

### HasParentEntityType

`func (o *SecretProcessesorInputConfigSettings) HasParentEntityType() bool`

HasParentEntityType returns a boolean if a field has been set.

### GetOrgId

`func (o *SecretProcessesorInputConfigSettings) GetOrgId() string`

GetOrgId returns the OrgId field if non-nil, zero value otherwise.

### GetOrgIdOk

`func (o *SecretProcessesorInputConfigSettings) GetOrgIdOk() (*string, bool)`

GetOrgIdOk returns a tuple with the OrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgId

`func (o *SecretProcessesorInputConfigSettings) SetOrgId(v string)`

SetOrgId sets OrgId field to given value.


### GetUserPoolId

`func (o *SecretProcessesorInputConfigSettings) GetUserPoolId() string`

GetUserPoolId returns the UserPoolId field if non-nil, zero value otherwise.

### GetUserPoolIdOk

`func (o *SecretProcessesorInputConfigSettings) GetUserPoolIdOk() (*string, bool)`

GetUserPoolIdOk returns a tuple with the UserPoolId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserPoolId

`func (o *SecretProcessesorInputConfigSettings) SetUserPoolId(v string)`

SetUserPoolId sets UserPoolId field to given value.

### HasUserPoolId

`func (o *SecretProcessesorInputConfigSettings) HasUserPoolId() bool`

HasUserPoolId returns a boolean if a field has been set.

### GetBootstrapServers

`func (o *SecretProcessesorInputConfigSettings) GetBootstrapServers() []string`

GetBootstrapServers returns the BootstrapServers field if non-nil, zero value otherwise.

### GetBootstrapServersOk

`func (o *SecretProcessesorInputConfigSettings) GetBootstrapServersOk() (*[]string, bool)`

GetBootstrapServersOk returns a tuple with the BootstrapServers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapServers

`func (o *SecretProcessesorInputConfigSettings) SetBootstrapServers(v []string)`

SetBootstrapServers sets BootstrapServers field to given value.


### GetStartOffset

`func (o *SecretProcessesorInputConfigSettings) GetStartOffset() KafkabaseStartOffset`

GetStartOffset returns the StartOffset field if non-nil, zero value otherwise.

### GetStartOffsetOk

`func (o *SecretProcessesorInputConfigSettings) GetStartOffsetOk() (*KafkabaseStartOffset, bool)`

GetStartOffsetOk returns a tuple with the StartOffset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartOffset

`func (o *SecretProcessesorInputConfigSettings) SetStartOffset(v KafkabaseStartOffset)`

SetStartOffset sets StartOffset field to given value.

### HasStartOffset

`func (o *SecretProcessesorInputConfigSettings) HasStartOffset() bool`

HasStartOffset returns a boolean if a field has been set.

### GetTopic

`func (o *SecretProcessesorInputConfigSettings) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *SecretProcessesorInputConfigSettings) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *SecretProcessesorInputConfigSettings) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetApiKeyId

`func (o *SecretProcessesorInputConfigSettings) GetApiKeyId() string`

GetApiKeyId returns the ApiKeyId field if non-nil, zero value otherwise.

### GetApiKeyIdOk

`func (o *SecretProcessesorInputConfigSettings) GetApiKeyIdOk() (*string, bool)`

GetApiKeyIdOk returns a tuple with the ApiKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKeyId

`func (o *SecretProcessesorInputConfigSettings) SetApiKeyId(v string)`

SetApiKeyId sets ApiKeyId field to given value.


### GetDomainName

`func (o *SecretProcessesorInputConfigSettings) GetDomainName() string`

GetDomainName returns the DomainName field if non-nil, zero value otherwise.

### GetDomainNameOk

`func (o *SecretProcessesorInputConfigSettings) GetDomainNameOk() (*string, bool)`

GetDomainNameOk returns a tuple with the DomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainName

`func (o *SecretProcessesorInputConfigSettings) SetDomainName(v string)`

SetDomainName sets DomainName field to given value.


### GetActorType

`func (o *SecretProcessesorInputConfigSettings) GetActorType() string`

GetActorType returns the ActorType field if non-nil, zero value otherwise.

### GetActorTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetActorTypeOk() (*string, bool)`

GetActorTypeOk returns a tuple with the ActorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorType

`func (o *SecretProcessesorInputConfigSettings) SetActorType(v string)`

SetActorType sets ActorType field to given value.

### HasActorType

`func (o *SecretProcessesorInputConfigSettings) HasActorType() bool`

HasActorType returns a boolean if a field has been set.

### GetCloudType

`func (o *SecretProcessesorInputConfigSettings) GetCloudType() string`

GetCloudType returns the CloudType field if non-nil, zero value otherwise.

### GetCloudTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetCloudTypeOk() (*string, bool)`

GetCloudTypeOk returns a tuple with the CloudType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudType

`func (o *SecretProcessesorInputConfigSettings) SetCloudType(v string)`

SetCloudType sets CloudType field to given value.

### HasCloudType

`func (o *SecretProcessesorInputConfigSettings) HasCloudType() bool`

HasCloudType returns a boolean if a field has been set.

### GetSort

`func (o *SecretProcessesorInputConfigSettings) GetSort() string`

GetSort returns the Sort field if non-nil, zero value otherwise.

### GetSortOk

`func (o *SecretProcessesorInputConfigSettings) GetSortOk() (*string, bool)`

GetSortOk returns a tuple with the Sort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSort

`func (o *SecretProcessesorInputConfigSettings) SetSort(v string)`

SetSort sets Sort field to given value.

### HasSort

`func (o *SecretProcessesorInputConfigSettings) HasSort() bool`

HasSort returns a boolean if a field has been set.

### GetTargetIndustries

`func (o *SecretProcessesorInputConfigSettings) GetTargetIndustries() string`

GetTargetIndustries returns the TargetIndustries field if non-nil, zero value otherwise.

### GetTargetIndustriesOk

`func (o *SecretProcessesorInputConfigSettings) GetTargetIndustriesOk() (*string, bool)`

GetTargetIndustriesOk returns a tuple with the TargetIndustries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetIndustries

`func (o *SecretProcessesorInputConfigSettings) SetTargetIndustries(v string)`

SetTargetIndustries sets TargetIndustries field to given value.

### HasTargetIndustries

`func (o *SecretProcessesorInputConfigSettings) HasTargetIndustries() bool`

HasTargetIndustries returns a boolean if a field has been set.

### GetAwsQueueUrl

`func (o *SecretProcessesorInputConfigSettings) GetAwsQueueUrl() string`

GetAwsQueueUrl returns the AwsQueueUrl field if non-nil, zero value otherwise.

### GetAwsQueueUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetAwsQueueUrlOk() (*string, bool)`

GetAwsQueueUrlOk returns a tuple with the AwsQueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsQueueUrl

`func (o *SecretProcessesorInputConfigSettings) SetAwsQueueUrl(v string)`

SetAwsQueueUrl sets AwsQueueUrl field to given value.


### GetAwsRegionName

`func (o *SecretProcessesorInputConfigSettings) GetAwsRegionName() string`

GetAwsRegionName returns the AwsRegionName field if non-nil, zero value otherwise.

### GetAwsRegionNameOk

`func (o *SecretProcessesorInputConfigSettings) GetAwsRegionNameOk() (*string, bool)`

GetAwsRegionNameOk returns a tuple with the AwsRegionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsRegionName

`func (o *SecretProcessesorInputConfigSettings) SetAwsRegionName(v string)`

SetAwsRegionName sets AwsRegionName field to given value.


### GetAwsS3Url

`func (o *SecretProcessesorInputConfigSettings) GetAwsS3Url() string`

GetAwsS3Url returns the AwsS3Url field if non-nil, zero value otherwise.

### GetAwsS3UrlOk

`func (o *SecretProcessesorInputConfigSettings) GetAwsS3UrlOk() (*string, bool)`

GetAwsS3UrlOk returns a tuple with the AwsS3Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsS3Url

`func (o *SecretProcessesorInputConfigSettings) SetAwsS3Url(v string)`

SetAwsS3Url sets AwsS3Url field to given value.


### GetVisibilityTimeout

`func (o *SecretProcessesorInputConfigSettings) GetVisibilityTimeout() int32`

GetVisibilityTimeout returns the VisibilityTimeout field if non-nil, zero value otherwise.

### GetVisibilityTimeoutOk

`func (o *SecretProcessesorInputConfigSettings) GetVisibilityTimeoutOk() (*int32, bool)`

GetVisibilityTimeoutOk returns a tuple with the VisibilityTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTimeout

`func (o *SecretProcessesorInputConfigSettings) SetVisibilityTimeout(v int32)`

SetVisibilityTimeout sets VisibilityTimeout field to given value.

### HasVisibilityTimeout

`func (o *SecretProcessesorInputConfigSettings) HasVisibilityTimeout() bool`

HasVisibilityTimeout returns a boolean if a field has been set.

### GetEnvironment

`func (o *SecretProcessesorInputConfigSettings) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *SecretProcessesorInputConfigSettings) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *SecretProcessesorInputConfigSettings) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.


### GetUserId

`func (o *SecretProcessesorInputConfigSettings) GetUserId() string`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *SecretProcessesorInputConfigSettings) GetUserIdOk() (*string, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *SecretProcessesorInputConfigSettings) SetUserId(v string)`

SetUserId sets UserId field to given value.


### GetApplicationKey

`func (o *SecretProcessesorInputConfigSettings) GetApplicationKey() ModelsSecret`

GetApplicationKey returns the ApplicationKey field if non-nil, zero value otherwise.

### GetApplicationKeyOk

`func (o *SecretProcessesorInputConfigSettings) GetApplicationKeyOk() (*ModelsSecret, bool)`

GetApplicationKeyOk returns a tuple with the ApplicationKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationKey

`func (o *SecretProcessesorInputConfigSettings) SetApplicationKey(v ModelsSecret)`

SetApplicationKey sets ApplicationKey field to given value.


### GetIndexes

`func (o *SecretProcessesorInputConfigSettings) GetIndexes() []string`

GetIndexes returns the Indexes field if non-nil, zero value otherwise.

### GetIndexesOk

`func (o *SecretProcessesorInputConfigSettings) GetIndexesOk() (*[]string, bool)`

GetIndexesOk returns a tuple with the Indexes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexes

`func (o *SecretProcessesorInputConfigSettings) SetIndexes(v []string)`

SetIndexes sets Indexes field to given value.

### HasIndexes

`func (o *SecretProcessesorInputConfigSettings) HasIndexes() bool`

HasIndexes returns a boolean if a field has been set.

### GetSite

`func (o *SecretProcessesorInputConfigSettings) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *SecretProcessesorInputConfigSettings) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *SecretProcessesorInputConfigSettings) SetSite(v string)`

SetSite sets Site field to given value.


### GetCategory

`func (o *SecretProcessesorInputConfigSettings) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *SecretProcessesorInputConfigSettings) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *SecretProcessesorInputConfigSettings) SetCategory(v string)`

SetCategory sets Category field to given value.


### GetFieldOption

`func (o *SecretProcessesorInputConfigSettings) GetFieldOption() TailscaleDeviceFields`

GetFieldOption returns the FieldOption field if non-nil, zero value otherwise.

### GetFieldOptionOk

`func (o *SecretProcessesorInputConfigSettings) GetFieldOptionOk() (*TailscaleDeviceFields, bool)`

GetFieldOptionOk returns a tuple with the FieldOption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldOption

`func (o *SecretProcessesorInputConfigSettings) SetFieldOption(v TailscaleDeviceFields)`

SetFieldOption sets FieldOption field to given value.


### GetSecret

`func (o *SecretProcessesorInputConfigSettings) GetSecret() ModelsSecret`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *SecretProcessesorInputConfigSettings) GetSecretOk() (*ModelsSecret, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *SecretProcessesorInputConfigSettings) SetSecret(v ModelsSecret)`

SetSecret sets Secret field to given value.


### GetAlertTypes

`func (o *SecretProcessesorInputConfigSettings) GetAlertTypes() []string`

GetAlertTypes returns the AlertTypes field if non-nil, zero value otherwise.

### GetAlertTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetAlertTypesOk() (*[]string, bool)`

GetAlertTypesOk returns a tuple with the AlertTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertTypes

`func (o *SecretProcessesorInputConfigSettings) SetAlertTypes(v []string)`

SetAlertTypes sets AlertTypes field to given value.

### HasAlertTypes

`func (o *SecretProcessesorInputConfigSettings) HasAlertTypes() bool`

HasAlertTypes returns a boolean if a field has been set.

### GetIncludeDocuments

`func (o *SecretProcessesorInputConfigSettings) GetIncludeDocuments() bool`

GetIncludeDocuments returns the IncludeDocuments field if non-nil, zero value otherwise.

### GetIncludeDocumentsOk

`func (o *SecretProcessesorInputConfigSettings) GetIncludeDocumentsOk() (*bool, bool)`

GetIncludeDocumentsOk returns a tuple with the IncludeDocuments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeDocuments

`func (o *SecretProcessesorInputConfigSettings) SetIncludeDocuments(v bool)`

SetIncludeDocuments sets IncludeDocuments field to given value.

### HasIncludeDocuments

`func (o *SecretProcessesorInputConfigSettings) HasIncludeDocuments() bool`

HasIncludeDocuments returns a boolean if a field has been set.

### GetMscoreGte

`func (o *SecretProcessesorInputConfigSettings) GetMscoreGte() int32`

GetMscoreGte returns the MscoreGte field if non-nil, zero value otherwise.

### GetMscoreGteOk

`func (o *SecretProcessesorInputConfigSettings) GetMscoreGteOk() (*int32, bool)`

GetMscoreGteOk returns a tuple with the MscoreGte field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMscoreGte

`func (o *SecretProcessesorInputConfigSettings) SetMscoreGte(v int32)`

SetMscoreGte sets MscoreGte field to given value.

### HasMscoreGte

`func (o *SecretProcessesorInputConfigSettings) HasMscoreGte() bool`

HasMscoreGte returns a boolean if a field has been set.

### GetSeverities

`func (o *SecretProcessesorInputConfigSettings) GetSeverities() []WizIssueSeverity`

GetSeverities returns the Severities field if non-nil, zero value otherwise.

### GetSeveritiesOk

`func (o *SecretProcessesorInputConfigSettings) GetSeveritiesOk() (*[]WizIssueSeverity, bool)`

GetSeveritiesOk returns a tuple with the Severities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverities

`func (o *SecretProcessesorInputConfigSettings) SetSeverities(v []WizIssueSeverity)`

SetSeverities sets Severities field to given value.

### HasSeverities

`func (o *SecretProcessesorInputConfigSettings) HasSeverities() bool`

HasSeverities returns a boolean if a field has been set.

### GetStatuses

`func (o *SecretProcessesorInputConfigSettings) GetStatuses() []string`

GetStatuses returns the Statuses field if non-nil, zero value otherwise.

### GetStatusesOk

`func (o *SecretProcessesorInputConfigSettings) GetStatusesOk() (*[]string, bool)`

GetStatusesOk returns a tuple with the Statuses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatuses

`func (o *SecretProcessesorInputConfigSettings) SetStatuses(v []string)`

SetStatuses sets Statuses field to given value.

### HasStatuses

`func (o *SecretProcessesorInputConfigSettings) HasStatuses() bool`

HasStatuses returns a boolean if a field has been set.

### GetTruncate

`func (o *SecretProcessesorInputConfigSettings) GetTruncate() int32`

GetTruncate returns the Truncate field if non-nil, zero value otherwise.

### GetTruncateOk

`func (o *SecretProcessesorInputConfigSettings) GetTruncateOk() (*int32, bool)`

GetTruncateOk returns a tuple with the Truncate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncate

`func (o *SecretProcessesorInputConfigSettings) SetTruncate(v int32)`

SetTruncate sets Truncate field to given value.

### HasTruncate

`func (o *SecretProcessesorInputConfigSettings) HasTruncate() bool`

HasTruncate returns a boolean if a field has been set.

### GetClusterName

`func (o *SecretProcessesorInputConfigSettings) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *SecretProcessesorInputConfigSettings) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *SecretProcessesorInputConfigSettings) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.


### GetNamespace

`func (o *SecretProcessesorInputConfigSettings) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *SecretProcessesorInputConfigSettings) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *SecretProcessesorInputConfigSettings) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) GetIngestionDelay() int32`

GetIngestionDelay returns the IngestionDelay field if non-nil, zero value otherwise.

### GetIngestionDelayOk

`func (o *SecretProcessesorInputConfigSettings) GetIngestionDelayOk() (*int32, bool)`

GetIngestionDelayOk returns a tuple with the IngestionDelay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) SetIngestionDelay(v int32)`

SetIngestionDelay sets IngestionDelay field to given value.

### HasIngestionDelay

`func (o *SecretProcessesorInputConfigSettings) HasIngestionDelay() bool`

HasIngestionDelay returns a boolean if a field has been set.

### GetWorkspaceId

`func (o *SecretProcessesorInputConfigSettings) GetWorkspaceId() string`

GetWorkspaceId returns the WorkspaceId field if non-nil, zero value otherwise.

### GetWorkspaceIdOk

`func (o *SecretProcessesorInputConfigSettings) GetWorkspaceIdOk() (*string, bool)`

GetWorkspaceIdOk returns a tuple with the WorkspaceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceId

`func (o *SecretProcessesorInputConfigSettings) SetWorkspaceId(v string)`

SetWorkspaceId sets WorkspaceId field to given value.


### GetAppName

`func (o *SecretProcessesorInputConfigSettings) GetAppName() string`

GetAppName returns the AppName field if non-nil, zero value otherwise.

### GetAppNameOk

`func (o *SecretProcessesorInputConfigSettings) GetAppNameOk() (*string, bool)`

GetAppNameOk returns a tuple with the AppName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppName

`func (o *SecretProcessesorInputConfigSettings) SetAppName(v string)`

SetAppName sets AppName field to given value.

### HasAppName

`func (o *SecretProcessesorInputConfigSettings) HasAppName() bool`

HasAppName returns a boolean if a field has been set.

### GetCloud

`func (o *SecretProcessesorInputConfigSettings) GetCloud() string`

GetCloud returns the Cloud field if non-nil, zero value otherwise.

### GetCloudOk

`func (o *SecretProcessesorInputConfigSettings) GetCloudOk() (*string, bool)`

GetCloudOk returns a tuple with the Cloud field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloud

`func (o *SecretProcessesorInputConfigSettings) SetCloud(v string)`

SetCloud sets Cloud field to given value.

### HasCloud

`func (o *SecretProcessesorInputConfigSettings) HasCloud() bool`

HasCloud returns a boolean if a field has been set.

### GetMemberCid

`func (o *SecretProcessesorInputConfigSettings) GetMemberCid() string`

GetMemberCid returns the MemberCid field if non-nil, zero value otherwise.

### GetMemberCidOk

`func (o *SecretProcessesorInputConfigSettings) GetMemberCidOk() (*string, bool)`

GetMemberCidOk returns a tuple with the MemberCid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberCid

`func (o *SecretProcessesorInputConfigSettings) SetMemberCid(v string)`

SetMemberCid sets MemberCid field to given value.

### HasMemberCid

`func (o *SecretProcessesorInputConfigSettings) HasMemberCid() bool`

HasMemberCid returns a boolean if a field has been set.

### GetPassword

`func (o *SecretProcessesorInputConfigSettings) GetPassword() ModelsSecret`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *SecretProcessesorInputConfigSettings) GetPasswordOk() (*ModelsSecret, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *SecretProcessesorInputConfigSettings) SetPassword(v ModelsSecret)`

SetPassword sets Password field to given value.


### GetUsername

`func (o *SecretProcessesorInputConfigSettings) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *SecretProcessesorInputConfigSettings) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *SecretProcessesorInputConfigSettings) SetUsername(v string)`

SetUsername sets Username field to given value.


### GetPool

`func (o *SecretProcessesorInputConfigSettings) GetPool() string`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *SecretProcessesorInputConfigSettings) GetPoolOk() (*string, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *SecretProcessesorInputConfigSettings) SetPool(v string)`

SetPool sets Pool field to given value.

### HasPool

`func (o *SecretProcessesorInputConfigSettings) HasPool() bool`

HasPool returns a boolean if a field has been set.

### GetTenant

`func (o *SecretProcessesorInputConfigSettings) GetTenant() string`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantOk() (*string, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *SecretProcessesorInputConfigSettings) SetTenant(v string)`

SetTenant sets Tenant field to given value.


### GetUserRoles

`func (o *SecretProcessesorInputConfigSettings) GetUserRoles() []string`

GetUserRoles returns the UserRoles field if non-nil, zero value otherwise.

### GetUserRolesOk

`func (o *SecretProcessesorInputConfigSettings) GetUserRolesOk() (*[]string, bool)`

GetUserRolesOk returns a tuple with the UserRoles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserRoles

`func (o *SecretProcessesorInputConfigSettings) SetUserRoles(v []string)`

SetUserRoles sets UserRoles field to given value.


### GetFetchResponses

`func (o *SecretProcessesorInputConfigSettings) GetFetchResponses() bool`

GetFetchResponses returns the FetchResponses field if non-nil, zero value otherwise.

### GetFetchResponsesOk

`func (o *SecretProcessesorInputConfigSettings) GetFetchResponsesOk() (*bool, bool)`

GetFetchResponsesOk returns a tuple with the FetchResponses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchResponses

`func (o *SecretProcessesorInputConfigSettings) SetFetchResponses(v bool)`

SetFetchResponses sets FetchResponses field to given value.

### HasFetchResponses

`func (o *SecretProcessesorInputConfigSettings) HasFetchResponses() bool`

HasFetchResponses returns a boolean if a field has been set.

### GetRecordType

`func (o *SecretProcessesorInputConfigSettings) GetRecordType() string`

GetRecordType returns the RecordType field if non-nil, zero value otherwise.

### GetRecordTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetRecordTypeOk() (*string, bool)`

GetRecordTypeOk returns a tuple with the RecordType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordType

`func (o *SecretProcessesorInputConfigSettings) SetRecordType(v string)`

SetRecordType sets RecordType field to given value.


### GetFleetUrl

`func (o *SecretProcessesorInputConfigSettings) GetFleetUrl() string`

GetFleetUrl returns the FleetUrl field if non-nil, zero value otherwise.

### GetFleetUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetFleetUrlOk() (*string, bool)`

GetFleetUrlOk returns a tuple with the FleetUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFleetUrl

`func (o *SecretProcessesorInputConfigSettings) SetFleetUrl(v string)`

SetFleetUrl sets FleetUrl field to given value.


### GetRepo

`func (o *SecretProcessesorInputConfigSettings) GetRepo() string`

GetRepo returns the Repo field if non-nil, zero value otherwise.

### GetRepoOk

`func (o *SecretProcessesorInputConfigSettings) GetRepoOk() (*string, bool)`

GetRepoOk returns a tuple with the Repo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepo

`func (o *SecretProcessesorInputConfigSettings) SetRepo(v string)`

SetRepo sets Repo field to given value.


### GetMaxJobExecutionHours

`func (o *SecretProcessesorInputConfigSettings) GetMaxJobExecutionHours() int32`

GetMaxJobExecutionHours returns the MaxJobExecutionHours field if non-nil, zero value otherwise.

### GetMaxJobExecutionHoursOk

`func (o *SecretProcessesorInputConfigSettings) GetMaxJobExecutionHoursOk() (*int32, bool)`

GetMaxJobExecutionHoursOk returns a tuple with the MaxJobExecutionHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxJobExecutionHours

`func (o *SecretProcessesorInputConfigSettings) SetMaxJobExecutionHours(v int32)`

SetMaxJobExecutionHours sets MaxJobExecutionHours field to given value.

### HasMaxJobExecutionHours

`func (o *SecretProcessesorInputConfigSettings) HasMaxJobExecutionHours() bool`

HasMaxJobExecutionHours returns a boolean if a field has been set.

### GetOwner

`func (o *SecretProcessesorInputConfigSettings) GetOwner() string`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *SecretProcessesorInputConfigSettings) GetOwnerOk() (*string, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *SecretProcessesorInputConfigSettings) SetOwner(v string)`

SetOwner sets Owner field to given value.


### GetScope

`func (o *SecretProcessesorInputConfigSettings) GetScope() GithubActionsWorkflowLogsWebhookScopeConfig`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *SecretProcessesorInputConfigSettings) GetScopeOk() (*GithubActionsWorkflowLogsWebhookScopeConfig, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *SecretProcessesorInputConfigSettings) SetScope(v GithubActionsWorkflowLogsWebhookScopeConfig)`

SetScope sets Scope field to given value.

### HasScope

`func (o *SecretProcessesorInputConfigSettings) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetWebhookSecret

`func (o *SecretProcessesorInputConfigSettings) GetWebhookSecret() ModelsSecret`

GetWebhookSecret returns the WebhookSecret field if non-nil, zero value otherwise.

### GetWebhookSecretOk

`func (o *SecretProcessesorInputConfigSettings) GetWebhookSecretOk() (*ModelsSecret, bool)`

GetWebhookSecretOk returns a tuple with the WebhookSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookSecret

`func (o *SecretProcessesorInputConfigSettings) SetWebhookSecret(v ModelsSecret)`

SetWebhookSecret sets WebhookSecret field to given value.


### GetRepoPath

`func (o *SecretProcessesorInputConfigSettings) GetRepoPath() string`

GetRepoPath returns the RepoPath field if non-nil, zero value otherwise.

### GetRepoPathOk

`func (o *SecretProcessesorInputConfigSettings) GetRepoPathOk() (*string, bool)`

GetRepoPathOk returns a tuple with the RepoPath field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepoPath

`func (o *SecretProcessesorInputConfigSettings) SetRepoPath(v string)`

SetRepoPath sets RepoPath field to given value.

### HasRepoPath

`func (o *SecretProcessesorInputConfigSettings) HasRepoPath() bool`

HasRepoPath returns a boolean if a field has been set.

### GetActions

`func (o *SecretProcessesorInputConfigSettings) GetActions() []string`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *SecretProcessesorInputConfigSettings) GetActionsOk() (*[]string, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *SecretProcessesorInputConfigSettings) SetActions(v []string)`

SetActions sets Actions field to given value.

### HasActions

`func (o *SecretProcessesorInputConfigSettings) HasActions() bool`

HasActions returns a boolean if a field has been set.

### GetActor

`func (o *SecretProcessesorInputConfigSettings) GetActor() string`

GetActor returns the Actor field if non-nil, zero value otherwise.

### GetActorOk

`func (o *SecretProcessesorInputConfigSettings) GetActorOk() (*string, bool)`

GetActorOk returns a tuple with the Actor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActor

`func (o *SecretProcessesorInputConfigSettings) SetActor(v string)`

SetActor sets Actor field to given value.

### HasActor

`func (o *SecretProcessesorInputConfigSettings) HasActor() bool`

HasActor returns a boolean if a field has been set.

### GetCountry

`func (o *SecretProcessesorInputConfigSettings) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *SecretProcessesorInputConfigSettings) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *SecretProcessesorInputConfigSettings) SetCountry(v string)`

SetCountry sets Country field to given value.

### HasCountry

`func (o *SecretProcessesorInputConfigSettings) HasCountry() bool`

HasCountry returns a boolean if a field has been set.

### GetEnterprise

`func (o *SecretProcessesorInputConfigSettings) GetEnterprise() string`

GetEnterprise returns the Enterprise field if non-nil, zero value otherwise.

### GetEnterpriseOk

`func (o *SecretProcessesorInputConfigSettings) GetEnterpriseOk() (*string, bool)`

GetEnterpriseOk returns a tuple with the Enterprise field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnterprise

`func (o *SecretProcessesorInputConfigSettings) SetEnterprise(v string)`

SetEnterprise sets Enterprise field to given value.

### HasEnterprise

`func (o *SecretProcessesorInputConfigSettings) HasEnterprise() bool`

HasEnterprise returns a boolean if a field has been set.

### GetInclude

`func (o *SecretProcessesorInputConfigSettings) GetInclude() string`

GetInclude returns the Include field if non-nil, zero value otherwise.

### GetIncludeOk

`func (o *SecretProcessesorInputConfigSettings) GetIncludeOk() (*string, bool)`

GetIncludeOk returns a tuple with the Include field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInclude

`func (o *SecretProcessesorInputConfigSettings) SetInclude(v string)`

SetInclude sets Include field to given value.

### HasInclude

`func (o *SecretProcessesorInputConfigSettings) HasInclude() bool`

HasInclude returns a boolean if a field has been set.

### GetRepository

`func (o *SecretProcessesorInputConfigSettings) GetRepository() string`

GetRepository returns the Repository field if non-nil, zero value otherwise.

### GetRepositoryOk

`func (o *SecretProcessesorInputConfigSettings) GetRepositoryOk() (*string, bool)`

GetRepositoryOk returns a tuple with the Repository field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRepository

`func (o *SecretProcessesorInputConfigSettings) SetRepository(v string)`

SetRepository sets Repository field to given value.

### HasRepository

`func (o *SecretProcessesorInputConfigSettings) HasRepository() bool`

HasRepository returns a boolean if a field has been set.

### GetUser

`func (o *SecretProcessesorInputConfigSettings) GetUser() string`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *SecretProcessesorInputConfigSettings) GetUserOk() (*string, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *SecretProcessesorInputConfigSettings) SetUser(v string)`

SetUser sets User field to given value.


### GetBotActionsOnly

`func (o *SecretProcessesorInputConfigSettings) GetBotActionsOnly() bool`

GetBotActionsOnly returns the BotActionsOnly field if non-nil, zero value otherwise.

### GetBotActionsOnlyOk

`func (o *SecretProcessesorInputConfigSettings) GetBotActionsOnlyOk() (*bool, bool)`

GetBotActionsOnlyOk returns a tuple with the BotActionsOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotActionsOnly

`func (o *SecretProcessesorInputConfigSettings) SetBotActionsOnly(v bool)`

SetBotActionsOnly sets BotActionsOnly field to given value.

### HasBotActionsOnly

`func (o *SecretProcessesorInputConfigSettings) HasBotActionsOnly() bool`

HasBotActionsOnly returns a boolean if a field has been set.

### GetPersonalAccessToken

`func (o *SecretProcessesorInputConfigSettings) GetPersonalAccessToken() ModelsSecret`

GetPersonalAccessToken returns the PersonalAccessToken field if non-nil, zero value otherwise.

### GetPersonalAccessTokenOk

`func (o *SecretProcessesorInputConfigSettings) GetPersonalAccessTokenOk() (*ModelsSecret, bool)`

GetPersonalAccessTokenOk returns a tuple with the PersonalAccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPersonalAccessToken

`func (o *SecretProcessesorInputConfigSettings) SetPersonalAccessToken(v ModelsSecret)`

SetPersonalAccessToken sets PersonalAccessToken field to given value.


### GetState

`func (o *SecretProcessesorInputConfigSettings) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *SecretProcessesorInputConfigSettings) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *SecretProcessesorInputConfigSettings) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *SecretProcessesorInputConfigSettings) HasState() bool`

HasState returns a boolean if a field has been set.

### GetConfidential

`func (o *SecretProcessesorInputConfigSettings) GetConfidential() bool`

GetConfidential returns the Confidential field if non-nil, zero value otherwise.

### GetConfidentialOk

`func (o *SecretProcessesorInputConfigSettings) GetConfidentialOk() (*bool, bool)`

GetConfidentialOk returns a tuple with the Confidential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidential

`func (o *SecretProcessesorInputConfigSettings) SetConfidential(v bool)`

SetConfidential sets Confidential field to given value.

### HasConfidential

`func (o *SecretProcessesorInputConfigSettings) HasConfidential() bool`

HasConfidential returns a boolean if a field has been set.

### GetGitlabUrl

`func (o *SecretProcessesorInputConfigSettings) GetGitlabUrl() string`

GetGitlabUrl returns the GitlabUrl field if non-nil, zero value otherwise.

### GetGitlabUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetGitlabUrlOk() (*string, bool)`

GetGitlabUrlOk returns a tuple with the GitlabUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGitlabUrl

`func (o *SecretProcessesorInputConfigSettings) SetGitlabUrl(v string)`

SetGitlabUrl sets GitlabUrl field to given value.


### GetProjectId

`func (o *SecretProcessesorInputConfigSettings) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *SecretProcessesorInputConfigSettings) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *SecretProcessesorInputConfigSettings) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.


### GetWithLabelDetails

`func (o *SecretProcessesorInputConfigSettings) GetWithLabelDetails() bool`

GetWithLabelDetails returns the WithLabelDetails field if non-nil, zero value otherwise.

### GetWithLabelDetailsOk

`func (o *SecretProcessesorInputConfigSettings) GetWithLabelDetailsOk() (*bool, bool)`

GetWithLabelDetailsOk returns a tuple with the WithLabelDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithLabelDetails

`func (o *SecretProcessesorInputConfigSettings) SetWithLabelDetails(v bool)`

SetWithLabelDetails sets WithLabelDetails field to given value.

### HasWithLabelDetails

`func (o *SecretProcessesorInputConfigSettings) HasWithLabelDetails() bool`

HasWithLabelDetails returns a boolean if a field has been set.

### GetLocation

`func (o *SecretProcessesorInputConfigSettings) GetLocation() string`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *SecretProcessesorInputConfigSettings) GetLocationOk() (*string, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *SecretProcessesorInputConfigSettings) SetLocation(v string)`

SetLocation sets Location field to given value.


### GetDisablePerUserInsight

`func (o *SecretProcessesorInputConfigSettings) GetDisablePerUserInsight() bool`

GetDisablePerUserInsight returns the DisablePerUserInsight field if non-nil, zero value otherwise.

### GetDisablePerUserInsightOk

`func (o *SecretProcessesorInputConfigSettings) GetDisablePerUserInsightOk() (*bool, bool)`

GetDisablePerUserInsightOk returns a tuple with the DisablePerUserInsight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisablePerUserInsight

`func (o *SecretProcessesorInputConfigSettings) SetDisablePerUserInsight(v bool)`

SetDisablePerUserInsight sets DisablePerUserInsight field to given value.

### HasDisablePerUserInsight

`func (o *SecretProcessesorInputConfigSettings) HasDisablePerUserInsight() bool`

HasDisablePerUserInsight returns a boolean if a field has been set.

### GetInstance

`func (o *SecretProcessesorInputConfigSettings) GetInstance() string`

GetInstance returns the Instance field if non-nil, zero value otherwise.

### GetInstanceOk

`func (o *SecretProcessesorInputConfigSettings) GetInstanceOk() (*string, bool)`

GetInstanceOk returns a tuple with the Instance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstance

`func (o *SecretProcessesorInputConfigSettings) SetInstance(v string)`

SetInstance sets Instance field to given value.

### HasInstance

`func (o *SecretProcessesorInputConfigSettings) HasInstance() bool`

HasInstance returns a boolean if a field has been set.

### GetBucketName

`func (o *SecretProcessesorInputConfigSettings) GetBucketName() string`

GetBucketName returns the BucketName field if non-nil, zero value otherwise.

### GetBucketNameOk

`func (o *SecretProcessesorInputConfigSettings) GetBucketNameOk() (*string, bool)`

GetBucketNameOk returns a tuple with the BucketName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucketName

`func (o *SecretProcessesorInputConfigSettings) SetBucketName(v string)`

SetBucketName sets BucketName field to given value.


### GetCredentialsJson

`func (o *SecretProcessesorInputConfigSettings) GetCredentialsJson() ModelsSecret`

GetCredentialsJson returns the CredentialsJson field if non-nil, zero value otherwise.

### GetCredentialsJsonOk

`func (o *SecretProcessesorInputConfigSettings) GetCredentialsJsonOk() (*ModelsSecret, bool)`

GetCredentialsJsonOk returns a tuple with the CredentialsJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentialsJson

`func (o *SecretProcessesorInputConfigSettings) SetCredentialsJson(v ModelsSecret)`

SetCredentialsJson sets CredentialsJson field to given value.


### GetSubscription

`func (o *SecretProcessesorInputConfigSettings) GetSubscription() string`

GetSubscription returns the Subscription field if non-nil, zero value otherwise.

### GetSubscriptionOk

`func (o *SecretProcessesorInputConfigSettings) GetSubscriptionOk() (*string, bool)`

GetSubscriptionOk returns a tuple with the Subscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscription

`func (o *SecretProcessesorInputConfigSettings) SetSubscription(v string)`

SetSubscription sets Subscription field to given value.


### GetAnalyzerArn

`func (o *SecretProcessesorInputConfigSettings) GetAnalyzerArn() string`

GetAnalyzerArn returns the AnalyzerArn field if non-nil, zero value otherwise.

### GetAnalyzerArnOk

`func (o *SecretProcessesorInputConfigSettings) GetAnalyzerArnOk() (*string, bool)`

GetAnalyzerArnOk returns a tuple with the AnalyzerArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalyzerArn

`func (o *SecretProcessesorInputConfigSettings) SetAnalyzerArn(v string)`

SetAnalyzerArn sets AnalyzerArn field to given value.

### HasAnalyzerArn

`func (o *SecretProcessesorInputConfigSettings) HasAnalyzerArn() bool`

HasAnalyzerArn returns a boolean if a field has been set.

### GetFilters

`func (o *SecretProcessesorInputConfigSettings) GetFilters() []SecurityGroupsFilter`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *SecretProcessesorInputConfigSettings) GetFiltersOk() (*[]SecurityGroupsFilter, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *SecretProcessesorInputConfigSettings) SetFilters(v []SecurityGroupsFilter)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *SecretProcessesorInputConfigSettings) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetEpmHost

`func (o *SecretProcessesorInputConfigSettings) GetEpmHost() string`

GetEpmHost returns the EpmHost field if non-nil, zero value otherwise.

### GetEpmHostOk

`func (o *SecretProcessesorInputConfigSettings) GetEpmHostOk() (*string, bool)`

GetEpmHostOk returns a tuple with the EpmHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEpmHost

`func (o *SecretProcessesorInputConfigSettings) SetEpmHost(v string)`

SetEpmHost sets EpmHost field to given value.


### GetIdentityHost

`func (o *SecretProcessesorInputConfigSettings) GetIdentityHost() string`

GetIdentityHost returns the IdentityHost field if non-nil, zero value otherwise.

### GetIdentityHostOk

`func (o *SecretProcessesorInputConfigSettings) GetIdentityHostOk() (*string, bool)`

GetIdentityHostOk returns a tuple with the IdentityHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityHost

`func (o *SecretProcessesorInputConfigSettings) SetIdentityHost(v string)`

SetIdentityHost sets IdentityHost field to given value.


### GetOauthAppId

`func (o *SecretProcessesorInputConfigSettings) GetOauthAppId() string`

GetOauthAppId returns the OauthAppId field if non-nil, zero value otherwise.

### GetOauthAppIdOk

`func (o *SecretProcessesorInputConfigSettings) GetOauthAppIdOk() (*string, bool)`

GetOauthAppIdOk returns a tuple with the OauthAppId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthAppId

`func (o *SecretProcessesorInputConfigSettings) SetOauthAppId(v string)`

SetOauthAppId sets OauthAppId field to given value.


### GetSetIds

`func (o *SecretProcessesorInputConfigSettings) GetSetIds() []string`

GetSetIds returns the SetIds field if non-nil, zero value otherwise.

### GetSetIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetSetIdsOk() (*[]string, bool)`

GetSetIdsOk returns a tuple with the SetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetIds

`func (o *SecretProcessesorInputConfigSettings) SetSetIds(v []string)`

SetSetIds sets SetIds field to given value.

### HasSetIds

`func (o *SecretProcessesorInputConfigSettings) HasSetIds() bool`

HasSetIds returns a boolean if a field has been set.

### GetEventTypes

`func (o *SecretProcessesorInputConfigSettings) GetEventTypes() []string`

GetEventTypes returns the EventTypes field if non-nil, zero value otherwise.

### GetEventTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetEventTypesOk() (*[]string, bool)`

GetEventTypesOk returns a tuple with the EventTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTypes

`func (o *SecretProcessesorInputConfigSettings) SetEventTypes(v []string)`

SetEventTypes sets EventTypes field to given value.


### GetAlertType

`func (o *SecretProcessesorInputConfigSettings) GetAlertType() string`

GetAlertType returns the AlertType field if non-nil, zero value otherwise.

### GetAlertTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetAlertTypeOk() (*string, bool)`

GetAlertTypeOk returns a tuple with the AlertType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertType

`func (o *SecretProcessesorInputConfigSettings) SetAlertType(v string)`

SetAlertType sets AlertType field to given value.

### HasAlertType

`func (o *SecretProcessesorInputConfigSettings) HasAlertType() bool`

HasAlertType returns a boolean if a field has been set.

### GetEmbed

`func (o *SecretProcessesorInputConfigSettings) GetEmbed() string`

GetEmbed returns the Embed field if non-nil, zero value otherwise.

### GetEmbedOk

`func (o *SecretProcessesorInputConfigSettings) GetEmbedOk() (*string, bool)`

GetEmbedOk returns a tuple with the Embed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbed

`func (o *SecretProcessesorInputConfigSettings) SetEmbed(v string)`

SetEmbed sets Embed field to given value.

### HasEmbed

`func (o *SecretProcessesorInputConfigSettings) HasEmbed() bool`

HasEmbed returns a boolean if a field has been set.

### GetPrimaryEntityType

`func (o *SecretProcessesorInputConfigSettings) GetPrimaryEntityType() string`

GetPrimaryEntityType returns the PrimaryEntityType field if non-nil, zero value otherwise.

### GetPrimaryEntityTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetPrimaryEntityTypeOk() (*string, bool)`

GetPrimaryEntityTypeOk returns a tuple with the PrimaryEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryEntityType

`func (o *SecretProcessesorInputConfigSettings) SetPrimaryEntityType(v string)`

SetPrimaryEntityType sets PrimaryEntityType field to given value.

### HasPrimaryEntityType

`func (o *SecretProcessesorInputConfigSettings) HasPrimaryEntityType() bool`

HasPrimaryEntityType returns a boolean if a field has been set.

### GetPrimaryEntityValue

`func (o *SecretProcessesorInputConfigSettings) GetPrimaryEntityValue() string`

GetPrimaryEntityValue returns the PrimaryEntityValue field if non-nil, zero value otherwise.

### GetPrimaryEntityValueOk

`func (o *SecretProcessesorInputConfigSettings) GetPrimaryEntityValueOk() (*string, bool)`

GetPrimaryEntityValueOk returns a tuple with the PrimaryEntityValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryEntityValue

`func (o *SecretProcessesorInputConfigSettings) SetPrimaryEntityValue(v string)`

SetPrimaryEntityValue sets PrimaryEntityValue field to given value.

### HasPrimaryEntityValue

`func (o *SecretProcessesorInputConfigSettings) HasPrimaryEntityValue() bool`

HasPrimaryEntityValue returns a boolean if a field has been set.

### GetGtiScore

`func (o *SecretProcessesorInputConfigSettings) GetGtiScore() int32`

GetGtiScore returns the GtiScore field if non-nil, zero value otherwise.

### GetGtiScoreOk

`func (o *SecretProcessesorInputConfigSettings) GetGtiScoreOk() (*int32, bool)`

GetGtiScoreOk returns a tuple with the GtiScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGtiScore

`func (o *SecretProcessesorInputConfigSettings) SetGtiScore(v int32)`

SetGtiScore sets GtiScore field to given value.

### HasGtiScore

`func (o *SecretProcessesorInputConfigSettings) HasGtiScore() bool`

HasGtiScore returns a boolean if a field has been set.

### GetAuditId

`func (o *SecretProcessesorInputConfigSettings) GetAuditId() string`

GetAuditId returns the AuditId field if non-nil, zero value otherwise.

### GetAuditIdOk

`func (o *SecretProcessesorInputConfigSettings) GetAuditIdOk() (*string, bool)`

GetAuditIdOk returns a tuple with the AuditId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditId

`func (o *SecretProcessesorInputConfigSettings) SetAuditId(v string)`

SetAuditId sets AuditId field to given value.


### GetSiemKey

`func (o *SecretProcessesorInputConfigSettings) GetSiemKey() ModelsSecret`

GetSiemKey returns the SiemKey field if non-nil, zero value otherwise.

### GetSiemKeyOk

`func (o *SecretProcessesorInputConfigSettings) GetSiemKeyOk() (*ModelsSecret, bool)`

GetSiemKeyOk returns a tuple with the SiemKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiemKey

`func (o *SecretProcessesorInputConfigSettings) SetSiemKey(v ModelsSecret)`

SetSiemKey sets SiemKey field to given value.


### GetControlIds

`func (o *SecretProcessesorInputConfigSettings) GetControlIds() []string`

GetControlIds returns the ControlIds field if non-nil, zero value otherwise.

### GetControlIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetControlIdsOk() (*[]string, bool)`

GetControlIdsOk returns a tuple with the ControlIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControlIds

`func (o *SecretProcessesorInputConfigSettings) SetControlIds(v []string)`

SetControlIds sets ControlIds field to given value.

### HasControlIds

`func (o *SecretProcessesorInputConfigSettings) HasControlIds() bool`

HasControlIds returns a boolean if a field has been set.

### GetHasNote

`func (o *SecretProcessesorInputConfigSettings) GetHasNote() WizNoteFilter`

GetHasNote returns the HasNote field if non-nil, zero value otherwise.

### GetHasNoteOk

`func (o *SecretProcessesorInputConfigSettings) GetHasNoteOk() (*WizNoteFilter, bool)`

GetHasNoteOk returns a tuple with the HasNote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNote

`func (o *SecretProcessesorInputConfigSettings) SetHasNote(v WizNoteFilter)`

SetHasNote sets HasNote field to given value.

### HasHasNote

`func (o *SecretProcessesorInputConfigSettings) HasHasNote() bool`

HasHasNote returns a boolean if a field has been set.

### GetHasRemediation

`func (o *SecretProcessesorInputConfigSettings) GetHasRemediation() WizRemediationFilter`

GetHasRemediation returns the HasRemediation field if non-nil, zero value otherwise.

### GetHasRemediationOk

`func (o *SecretProcessesorInputConfigSettings) GetHasRemediationOk() (*WizRemediationFilter, bool)`

GetHasRemediationOk returns a tuple with the HasRemediation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasRemediation

`func (o *SecretProcessesorInputConfigSettings) SetHasRemediation(v WizRemediationFilter)`

SetHasRemediation sets HasRemediation field to given value.

### HasHasRemediation

`func (o *SecretProcessesorInputConfigSettings) HasHasRemediation() bool`

HasHasRemediation returns a boolean if a field has been set.

### GetHasServiceTicket

`func (o *SecretProcessesorInputConfigSettings) GetHasServiceTicket() WizServiceTicketFilter`

GetHasServiceTicket returns the HasServiceTicket field if non-nil, zero value otherwise.

### GetHasServiceTicketOk

`func (o *SecretProcessesorInputConfigSettings) GetHasServiceTicketOk() (*WizServiceTicketFilter, bool)`

GetHasServiceTicketOk returns a tuple with the HasServiceTicket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasServiceTicket

`func (o *SecretProcessesorInputConfigSettings) SetHasServiceTicket(v WizServiceTicketFilter)`

SetHasServiceTicket sets HasServiceTicket field to given value.

### HasHasServiceTicket

`func (o *SecretProcessesorInputConfigSettings) HasHasServiceTicket() bool`

HasHasServiceTicket returns a boolean if a field has been set.

### GetIssueIds

`func (o *SecretProcessesorInputConfigSettings) GetIssueIds() []string`

GetIssueIds returns the IssueIds field if non-nil, zero value otherwise.

### GetIssueIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetIssueIdsOk() (*[]string, bool)`

GetIssueIdsOk returns a tuple with the IssueIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueIds

`func (o *SecretProcessesorInputConfigSettings) SetIssueIds(v []string)`

SetIssueIds sets IssueIds field to given value.

### HasIssueIds

`func (o *SecretProcessesorInputConfigSettings) HasIssueIds() bool`

HasIssueIds returns a boolean if a field has been set.

### GetIssueTypes

`func (o *SecretProcessesorInputConfigSettings) GetIssueTypes() []WizIssueType`

GetIssueTypes returns the IssueTypes field if non-nil, zero value otherwise.

### GetIssueTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetIssueTypesOk() (*[]WizIssueType, bool)`

GetIssueTypesOk returns a tuple with the IssueTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueTypes

`func (o *SecretProcessesorInputConfigSettings) SetIssueTypes(v []WizIssueType)`

SetIssueTypes sets IssueTypes field to given value.

### HasIssueTypes

`func (o *SecretProcessesorInputConfigSettings) HasIssueTypes() bool`

HasIssueTypes returns a boolean if a field has been set.

### GetProjectIds

`func (o *SecretProcessesorInputConfigSettings) GetProjectIds() []string`

GetProjectIds returns the ProjectIds field if non-nil, zero value otherwise.

### GetProjectIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetProjectIdsOk() (*[]string, bool)`

GetProjectIdsOk returns a tuple with the ProjectIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectIds

`func (o *SecretProcessesorInputConfigSettings) SetProjectIds(v []string)`

SetProjectIds sets ProjectIds field to given value.


### GetRelatedEntityId

`func (o *SecretProcessesorInputConfigSettings) GetRelatedEntityId() string`

GetRelatedEntityId returns the RelatedEntityId field if non-nil, zero value otherwise.

### GetRelatedEntityIdOk

`func (o *SecretProcessesorInputConfigSettings) GetRelatedEntityIdOk() (*string, bool)`

GetRelatedEntityIdOk returns a tuple with the RelatedEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedEntityId

`func (o *SecretProcessesorInputConfigSettings) SetRelatedEntityId(v string)`

SetRelatedEntityId sets RelatedEntityId field to given value.

### HasRelatedEntityId

`func (o *SecretProcessesorInputConfigSettings) HasRelatedEntityId() bool`

HasRelatedEntityId returns a boolean if a field has been set.

### GetResolutionReasons

`func (o *SecretProcessesorInputConfigSettings) GetResolutionReasons() []WizResolutionReason`

GetResolutionReasons returns the ResolutionReasons field if non-nil, zero value otherwise.

### GetResolutionReasonsOk

`func (o *SecretProcessesorInputConfigSettings) GetResolutionReasonsOk() (*[]WizResolutionReason, bool)`

GetResolutionReasonsOk returns a tuple with the ResolutionReasons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolutionReasons

`func (o *SecretProcessesorInputConfigSettings) SetResolutionReasons(v []WizResolutionReason)`

SetResolutionReasons sets ResolutionReasons field to given value.

### HasResolutionReasons

`func (o *SecretProcessesorInputConfigSettings) HasResolutionReasons() bool`

HasResolutionReasons returns a boolean if a field has been set.

### GetRiskEqualsAll

`func (o *SecretProcessesorInputConfigSettings) GetRiskEqualsAll() []WizRiskType`

GetRiskEqualsAll returns the RiskEqualsAll field if non-nil, zero value otherwise.

### GetRiskEqualsAllOk

`func (o *SecretProcessesorInputConfigSettings) GetRiskEqualsAllOk() (*[]WizRiskType, bool)`

GetRiskEqualsAllOk returns a tuple with the RiskEqualsAll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRiskEqualsAll

`func (o *SecretProcessesorInputConfigSettings) SetRiskEqualsAll(v []WizRiskType)`

SetRiskEqualsAll sets RiskEqualsAll field to given value.

### HasRiskEqualsAll

`func (o *SecretProcessesorInputConfigSettings) HasRiskEqualsAll() bool`

HasRiskEqualsAll returns a boolean if a field has been set.

### GetRiskEqualsAny

`func (o *SecretProcessesorInputConfigSettings) GetRiskEqualsAny() []WizRiskType`

GetRiskEqualsAny returns the RiskEqualsAny field if non-nil, zero value otherwise.

### GetRiskEqualsAnyOk

`func (o *SecretProcessesorInputConfigSettings) GetRiskEqualsAnyOk() (*[]WizRiskType, bool)`

GetRiskEqualsAnyOk returns a tuple with the RiskEqualsAny field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRiskEqualsAny

`func (o *SecretProcessesorInputConfigSettings) SetRiskEqualsAny(v []WizRiskType)`

SetRiskEqualsAny sets RiskEqualsAny field to given value.

### HasRiskEqualsAny

`func (o *SecretProcessesorInputConfigSettings) HasRiskEqualsAny() bool`

HasRiskEqualsAny returns a boolean if a field has been set.

### GetSearchQuery

`func (o *SecretProcessesorInputConfigSettings) GetSearchQuery() string`

GetSearchQuery returns the SearchQuery field if non-nil, zero value otherwise.

### GetSearchQueryOk

`func (o *SecretProcessesorInputConfigSettings) GetSearchQueryOk() (*string, bool)`

GetSearchQueryOk returns a tuple with the SearchQuery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchQuery

`func (o *SecretProcessesorInputConfigSettings) SetSearchQuery(v string)`

SetSearchQuery sets SearchQuery field to given value.

### HasSearchQuery

`func (o *SecretProcessesorInputConfigSettings) HasSearchQuery() bool`

HasSearchQuery returns a boolean if a field has been set.

### GetSecurityScan

`func (o *SecretProcessesorInputConfigSettings) GetSecurityScan() string`

GetSecurityScan returns the SecurityScan field if non-nil, zero value otherwise.

### GetSecurityScanOk

`func (o *SecretProcessesorInputConfigSettings) GetSecurityScanOk() (*string, bool)`

GetSecurityScanOk returns a tuple with the SecurityScan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityScan

`func (o *SecretProcessesorInputConfigSettings) SetSecurityScan(v string)`

SetSecurityScan sets SecurityScan field to given value.

### HasSecurityScan

`func (o *SecretProcessesorInputConfigSettings) HasSecurityScan() bool`

HasSecurityScan returns a boolean if a field has been set.

### GetStackLayers

`func (o *SecretProcessesorInputConfigSettings) GetStackLayers() []WizStackLayer`

GetStackLayers returns the StackLayers field if non-nil, zero value otherwise.

### GetStackLayersOk

`func (o *SecretProcessesorInputConfigSettings) GetStackLayersOk() (*[]WizStackLayer, bool)`

GetStackLayersOk returns a tuple with the StackLayers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackLayers

`func (o *SecretProcessesorInputConfigSettings) SetStackLayers(v []WizStackLayer)`

SetStackLayers sets StackLayers field to given value.

### HasStackLayers

`func (o *SecretProcessesorInputConfigSettings) HasStackLayers() bool`

HasStackLayers returns a boolean if a field has been set.

### GetTenantDataCenter

`func (o *SecretProcessesorInputConfigSettings) GetTenantDataCenter() string`

GetTenantDataCenter returns the TenantDataCenter field if non-nil, zero value otherwise.

### GetTenantDataCenterOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantDataCenterOk() (*string, bool)`

GetTenantDataCenterOk returns a tuple with the TenantDataCenter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantDataCenter

`func (o *SecretProcessesorInputConfigSettings) SetTenantDataCenter(v string)`

SetTenantDataCenter sets TenantDataCenter field to given value.


### GetSections

`func (o *SecretProcessesorInputConfigSettings) GetSections() []string`

GetSections returns the Sections field if non-nil, zero value otherwise.

### GetSectionsOk

`func (o *SecretProcessesorInputConfigSettings) GetSectionsOk() (*[]string, bool)`

GetSectionsOk returns a tuple with the Sections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSections

`func (o *SecretProcessesorInputConfigSettings) SetSections(v []string)`

SetSections sets Sections field to given value.

### HasSections

`func (o *SecretProcessesorInputConfigSettings) HasSections() bool`

HasSections returns a boolean if a field has been set.

### GetDomain

`func (o *SecretProcessesorInputConfigSettings) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *SecretProcessesorInputConfigSettings) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *SecretProcessesorInputConfigSettings) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetSecurityConfig

`func (o *SecretProcessesorInputConfigSettings) GetSecurityConfig() KafkabaseSecurityConfig`

GetSecurityConfig returns the SecurityConfig field if non-nil, zero value otherwise.

### GetSecurityConfigOk

`func (o *SecretProcessesorInputConfigSettings) GetSecurityConfigOk() (*KafkabaseSecurityConfig, bool)`

GetSecurityConfigOk returns a tuple with the SecurityConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityConfig

`func (o *SecretProcessesorInputConfigSettings) SetSecurityConfig(v KafkabaseSecurityConfig)`

SetSecurityConfig sets SecurityConfig field to given value.

### HasSecurityConfig

`func (o *SecretProcessesorInputConfigSettings) HasSecurityConfig() bool`

HasSecurityConfig returns a boolean if a field has been set.

### GetKmsType

`func (o *SecretProcessesorInputConfigSettings) GetKmsType() KmsKMSTtype`

GetKmsType returns the KmsType field if non-nil, zero value otherwise.

### GetKmsTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetKmsTypeOk() (*KmsKMSTtype, bool)`

GetKmsTypeOk returns a tuple with the KmsType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKmsType

`func (o *SecretProcessesorInputConfigSettings) SetKmsType(v KmsKMSTtype)`

SetKmsType sets KmsType field to given value.

### HasKmsType

`func (o *SecretProcessesorInputConfigSettings) HasKmsType() bool`

HasKmsType returns a boolean if a field has been set.

### GetAuditLogTypes

`func (o *SecretProcessesorInputConfigSettings) GetAuditLogTypes() []string`

GetAuditLogTypes returns the AuditLogTypes field if non-nil, zero value otherwise.

### GetAuditLogTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetAuditLogTypesOk() (*[]string, bool)`

GetAuditLogTypesOk returns a tuple with the AuditLogTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuditLogTypes

`func (o *SecretProcessesorInputConfigSettings) SetAuditLogTypes(v []string)`

SetAuditLogTypes sets AuditLogTypes field to given value.

### HasAuditLogTypes

`func (o *SecretProcessesorInputConfigSettings) HasAuditLogTypes() bool`

HasAuditLogTypes returns a boolean if a field has been set.

### GetInputMode

`func (o *SecretProcessesorInputConfigSettings) GetInputMode() LogEventsStreamInputMode`

GetInputMode returns the InputMode field if non-nil, zero value otherwise.

### GetInputModeOk

`func (o *SecretProcessesorInputConfigSettings) GetInputModeOk() (*LogEventsStreamInputMode, bool)`

GetInputModeOk returns a tuple with the InputMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputMode

`func (o *SecretProcessesorInputConfigSettings) SetInputMode(v LogEventsStreamInputMode)`

SetInputMode sets InputMode field to given value.


### GetLogCategories

`func (o *SecretProcessesorInputConfigSettings) GetLogCategories() []string`

GetLogCategories returns the LogCategories field if non-nil, zero value otherwise.

### GetLogCategoriesOk

`func (o *SecretProcessesorInputConfigSettings) GetLogCategoriesOk() (*[]string, bool)`

GetLogCategoriesOk returns a tuple with the LogCategories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogCategories

`func (o *SecretProcessesorInputConfigSettings) SetLogCategories(v []string)`

SetLogCategories sets LogCategories field to given value.


### GetAccountType

`func (o *SecretProcessesorInputConfigSettings) GetAccountType() string`

GetAccountType returns the AccountType field if non-nil, zero value otherwise.

### GetAccountTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountTypeOk() (*string, bool)`

GetAccountTypeOk returns a tuple with the AccountType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountType

`func (o *SecretProcessesorInputConfigSettings) SetAccountType(v string)`

SetAccountType sets AccountType field to given value.

### HasAccountType

`func (o *SecretProcessesorInputConfigSettings) HasAccountType() bool`

HasAccountType returns a boolean if a field has been set.

### GetResourceType

`func (o *SecretProcessesorInputConfigSettings) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *SecretProcessesorInputConfigSettings) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.

### HasResourceType

`func (o *SecretProcessesorInputConfigSettings) HasResourceType() bool`

HasResourceType returns a boolean if a field has been set.

### GetAccountName

`func (o *SecretProcessesorInputConfigSettings) GetAccountName() string`

GetAccountName returns the AccountName field if non-nil, zero value otherwise.

### GetAccountNameOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountNameOk() (*string, bool)`

GetAccountNameOk returns a tuple with the AccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountName

`func (o *SecretProcessesorInputConfigSettings) SetAccountName(v string)`

SetAccountName sets AccountName field to given value.

### HasAccountName

`func (o *SecretProcessesorInputConfigSettings) HasAccountName() bool`

HasAccountName returns a boolean if a field has been set.

### GetDecodeBase64Messages

`func (o *SecretProcessesorInputConfigSettings) GetDecodeBase64Messages() bool`

GetDecodeBase64Messages returns the DecodeBase64Messages field if non-nil, zero value otherwise.

### GetDecodeBase64MessagesOk

`func (o *SecretProcessesorInputConfigSettings) GetDecodeBase64MessagesOk() (*bool, bool)`

GetDecodeBase64MessagesOk returns a tuple with the DecodeBase64Messages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecodeBase64Messages

`func (o *SecretProcessesorInputConfigSettings) SetDecodeBase64Messages(v bool)`

SetDecodeBase64Messages sets DecodeBase64Messages field to given value.

### HasDecodeBase64Messages

`func (o *SecretProcessesorInputConfigSettings) HasDecodeBase64Messages() bool`

HasDecodeBase64Messages returns a boolean if a field has been set.

### GetQueueName

`func (o *SecretProcessesorInputConfigSettings) GetQueueName() string`

GetQueueName returns the QueueName field if non-nil, zero value otherwise.

### GetQueueNameOk

`func (o *SecretProcessesorInputConfigSettings) GetQueueNameOk() (*string, bool)`

GetQueueNameOk returns a tuple with the QueueName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueName

`func (o *SecretProcessesorInputConfigSettings) SetQueueName(v string)`

SetQueueName sets QueueName field to given value.

### HasQueueName

`func (o *SecretProcessesorInputConfigSettings) HasQueueName() bool`

HasQueueName returns a boolean if a field has been set.

### GetVisibilityTimeoutSeconds

`func (o *SecretProcessesorInputConfigSettings) GetVisibilityTimeoutSeconds() int32`

GetVisibilityTimeoutSeconds returns the VisibilityTimeoutSeconds field if non-nil, zero value otherwise.

### GetVisibilityTimeoutSecondsOk

`func (o *SecretProcessesorInputConfigSettings) GetVisibilityTimeoutSecondsOk() (*int32, bool)`

GetVisibilityTimeoutSecondsOk returns a tuple with the VisibilityTimeoutSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibilityTimeoutSeconds

`func (o *SecretProcessesorInputConfigSettings) SetVisibilityTimeoutSeconds(v int32)`

SetVisibilityTimeoutSeconds sets VisibilityTimeoutSeconds field to given value.

### HasVisibilityTimeoutSeconds

`func (o *SecretProcessesorInputConfigSettings) HasVisibilityTimeoutSeconds() bool`

HasVisibilityTimeoutSeconds returns a boolean if a field has been set.

### GetLogType

`func (o *SecretProcessesorInputConfigSettings) GetLogType() string`

GetLogType returns the LogType field if non-nil, zero value otherwise.

### GetLogTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetLogTypeOk() (*string, bool)`

GetLogTypeOk returns a tuple with the LogType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogType

`func (o *SecretProcessesorInputConfigSettings) SetLogType(v string)`

SetLogType sets LogType field to given value.


### GetCertificateId

`func (o *SecretProcessesorInputConfigSettings) GetCertificateId() string`

GetCertificateId returns the CertificateId field if non-nil, zero value otherwise.

### GetCertificateIdOk

`func (o *SecretProcessesorInputConfigSettings) GetCertificateIdOk() (*string, bool)`

GetCertificateIdOk returns a tuple with the CertificateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificateId

`func (o *SecretProcessesorInputConfigSettings) SetCertificateId(v string)`

SetCertificateId sets CertificateId field to given value.


### GetRecordTypeIds

`func (o *SecretProcessesorInputConfigSettings) GetRecordTypeIds() []string`

GetRecordTypeIds returns the RecordTypeIds field if non-nil, zero value otherwise.

### GetRecordTypeIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetRecordTypeIdsOk() (*[]string, bool)`

GetRecordTypeIdsOk returns a tuple with the RecordTypeIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordTypeIds

`func (o *SecretProcessesorInputConfigSettings) SetRecordTypeIds(v []string)`

SetRecordTypeIds sets RecordTypeIds field to given value.


### GetEventStates

`func (o *SecretProcessesorInputConfigSettings) GetEventStates() []string`

GetEventStates returns the EventStates field if non-nil, zero value otherwise.

### GetEventStatesOk

`func (o *SecretProcessesorInputConfigSettings) GetEventStatesOk() (*[]string, bool)`

GetEventStatesOk returns a tuple with the EventStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventStates

`func (o *SecretProcessesorInputConfigSettings) SetEventStates(v []string)`

SetEventStates sets EventStates field to given value.

### HasEventStates

`func (o *SecretProcessesorInputConfigSettings) HasEventStates() bool`

HasEventStates returns a boolean if a field has been set.

### GetCvssV3Severity

`func (o *SecretProcessesorInputConfigSettings) GetCvssV3Severity() NistCVSSV3Severity`

GetCvssV3Severity returns the CvssV3Severity field if non-nil, zero value otherwise.

### GetCvssV3SeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetCvssV3SeverityOk() (*NistCVSSV3Severity, bool)`

GetCvssV3SeverityOk returns a tuple with the CvssV3Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCvssV3Severity

`func (o *SecretProcessesorInputConfigSettings) SetCvssV3Severity(v NistCVSSV3Severity)`

SetCvssV3Severity sets CvssV3Severity field to given value.

### HasCvssV3Severity

`func (o *SecretProcessesorInputConfigSettings) HasCvssV3Severity() bool`

HasCvssV3Severity returns a boolean if a field has been set.

### GetNoRejected

`func (o *SecretProcessesorInputConfigSettings) GetNoRejected() bool`

GetNoRejected returns the NoRejected field if non-nil, zero value otherwise.

### GetNoRejectedOk

`func (o *SecretProcessesorInputConfigSettings) GetNoRejectedOk() (*bool, bool)`

GetNoRejectedOk returns a tuple with the NoRejected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNoRejected

`func (o *SecretProcessesorInputConfigSettings) SetNoRejected(v bool)`

SetNoRejected sets NoRejected field to given value.

### HasNoRejected

`func (o *SecretProcessesorInputConfigSettings) HasNoRejected() bool`

HasNoRejected returns a boolean if a field has been set.

### GetEndpoint

`func (o *SecretProcessesorInputConfigSettings) GetEndpoint() string`

GetEndpoint returns the Endpoint field if non-nil, zero value otherwise.

### GetEndpointOk

`func (o *SecretProcessesorInputConfigSettings) GetEndpointOk() (*string, bool)`

GetEndpointOk returns a tuple with the Endpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpoint

`func (o *SecretProcessesorInputConfigSettings) SetEndpoint(v string)`

SetEndpoint sets Endpoint field to given value.


### GetSkipSslVerification

`func (o *SecretProcessesorInputConfigSettings) GetSkipSslVerification() bool`

GetSkipSslVerification returns the SkipSslVerification field if non-nil, zero value otherwise.

### GetSkipSslVerificationOk

`func (o *SecretProcessesorInputConfigSettings) GetSkipSslVerificationOk() (*bool, bool)`

GetSkipSslVerificationOk returns a tuple with the SkipSslVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipSslVerification

`func (o *SecretProcessesorInputConfigSettings) SetSkipSslVerification(v bool)`

SetSkipSslVerification sets SkipSslVerification field to given value.

### HasSkipSslVerification

`func (o *SecretProcessesorInputConfigSettings) HasSkipSslVerification() bool`

HasSkipSslVerification returns a boolean if a field has been set.

### GetUsePathStyle

`func (o *SecretProcessesorInputConfigSettings) GetUsePathStyle() bool`

GetUsePathStyle returns the UsePathStyle field if non-nil, zero value otherwise.

### GetUsePathStyleOk

`func (o *SecretProcessesorInputConfigSettings) GetUsePathStyleOk() (*bool, bool)`

GetUsePathStyleOk returns a tuple with the UsePathStyle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsePathStyle

`func (o *SecretProcessesorInputConfigSettings) SetUsePathStyle(v bool)`

SetUsePathStyle sets UsePathStyle field to given value.

### HasUsePathStyle

`func (o *SecretProcessesorInputConfigSettings) HasUsePathStyle() bool`

HasUsePathStyle returns a boolean if a field has been set.

### GetOrgUrl

`func (o *SecretProcessesorInputConfigSettings) GetOrgUrl() string`

GetOrgUrl returns the OrgUrl field if non-nil, zero value otherwise.

### GetOrgUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetOrgUrlOk() (*string, bool)`

GetOrgUrlOk returns a tuple with the OrgUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgUrl

`func (o *SecretProcessesorInputConfigSettings) SetOrgUrl(v string)`

SetOrgUrl sets OrgUrl field to given value.

### HasOrgUrl

`func (o *SecretProcessesorInputConfigSettings) HasOrgUrl() bool`

HasOrgUrl returns a boolean if a field has been set.

### GetSubdomain

`func (o *SecretProcessesorInputConfigSettings) GetSubdomain() string`

GetSubdomain returns the Subdomain field if non-nil, zero value otherwise.

### GetSubdomainOk

`func (o *SecretProcessesorInputConfigSettings) GetSubdomainOk() (*string, bool)`

GetSubdomainOk returns a tuple with the Subdomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubdomain

`func (o *SecretProcessesorInputConfigSettings) SetSubdomain(v string)`

SetSubdomain sets Subdomain field to given value.


### GetModel

`func (o *SecretProcessesorInputConfigSettings) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *SecretProcessesorInputConfigSettings) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *SecretProcessesorInputConfigSettings) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *SecretProcessesorInputConfigSettings) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetConfidence

`func (o *SecretProcessesorInputConfigSettings) GetConfidence() int32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *SecretProcessesorInputConfigSettings) GetConfidenceOk() (*int32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *SecretProcessesorInputConfigSettings) SetConfidence(v int32)`

SetConfidence sets Confidence field to given value.

### HasConfidence

`func (o *SecretProcessesorInputConfigSettings) HasConfidence() bool`

HasConfidence returns a boolean if a field has been set.

### GetFilterMode

`func (o *SecretProcessesorInputConfigSettings) GetFilterMode() string`

GetFilterMode returns the FilterMode field if non-nil, zero value otherwise.

### GetFilterModeOk

`func (o *SecretProcessesorInputConfigSettings) GetFilterModeOk() (*string, bool)`

GetFilterModeOk returns a tuple with the FilterMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterMode

`func (o *SecretProcessesorInputConfigSettings) SetFilterMode(v string)`

SetFilterMode sets FilterMode field to given value.

### HasFilterMode

`func (o *SecretProcessesorInputConfigSettings) HasFilterMode() bool`

HasFilterMode returns a boolean if a field has been set.

### GetPatternType

`func (o *SecretProcessesorInputConfigSettings) GetPatternType() string`

GetPatternType returns the PatternType field if non-nil, zero value otherwise.

### GetPatternTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetPatternTypeOk() (*string, bool)`

GetPatternTypeOk returns a tuple with the PatternType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatternType

`func (o *SecretProcessesorInputConfigSettings) SetPatternType(v string)`

SetPatternType sets PatternType field to given value.

### HasPatternType

`func (o *SecretProcessesorInputConfigSettings) HasPatternType() bool`

HasPatternType returns a boolean if a field has been set.

### GetCategoryType

`func (o *SecretProcessesorInputConfigSettings) GetCategoryType() string`

GetCategoryType returns the CategoryType field if non-nil, zero value otherwise.

### GetCategoryTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetCategoryTypeOk() (*string, bool)`

GetCategoryTypeOk returns a tuple with the CategoryType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategoryType

`func (o *SecretProcessesorInputConfigSettings) SetCategoryType(v string)`

SetCategoryType sets CategoryType field to given value.

### HasCategoryType

`func (o *SecretProcessesorInputConfigSettings) HasCategoryType() bool`

HasCategoryType returns a boolean if a field has been set.

### GetCompartmentOcid

`func (o *SecretProcessesorInputConfigSettings) GetCompartmentOcid() string`

GetCompartmentOcid returns the CompartmentOcid field if non-nil, zero value otherwise.

### GetCompartmentOcidOk

`func (o *SecretProcessesorInputConfigSettings) GetCompartmentOcidOk() (*string, bool)`

GetCompartmentOcidOk returns a tuple with the CompartmentOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompartmentOcid

`func (o *SecretProcessesorInputConfigSettings) SetCompartmentOcid(v string)`

SetCompartmentOcid sets CompartmentOcid field to given value.


### GetFingerprint

`func (o *SecretProcessesorInputConfigSettings) GetFingerprint() string`

GetFingerprint returns the Fingerprint field if non-nil, zero value otherwise.

### GetFingerprintOk

`func (o *SecretProcessesorInputConfigSettings) GetFingerprintOk() (*string, bool)`

GetFingerprintOk returns a tuple with the Fingerprint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFingerprint

`func (o *SecretProcessesorInputConfigSettings) SetFingerprint(v string)`

SetFingerprint sets Fingerprint field to given value.


### GetPrivateKey

`func (o *SecretProcessesorInputConfigSettings) GetPrivateKey() ModelsSecret`

GetPrivateKey returns the PrivateKey field if non-nil, zero value otherwise.

### GetPrivateKeyOk

`func (o *SecretProcessesorInputConfigSettings) GetPrivateKeyOk() (*ModelsSecret, bool)`

GetPrivateKeyOk returns a tuple with the PrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKey

`func (o *SecretProcessesorInputConfigSettings) SetPrivateKey(v ModelsSecret)`

SetPrivateKey sets PrivateKey field to given value.


### GetPrivateKeyPassphrase

`func (o *SecretProcessesorInputConfigSettings) GetPrivateKeyPassphrase() ModelsSecret`

GetPrivateKeyPassphrase returns the PrivateKeyPassphrase field if non-nil, zero value otherwise.

### GetPrivateKeyPassphraseOk

`func (o *SecretProcessesorInputConfigSettings) GetPrivateKeyPassphraseOk() (*ModelsSecret, bool)`

GetPrivateKeyPassphraseOk returns a tuple with the PrivateKeyPassphrase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateKeyPassphrase

`func (o *SecretProcessesorInputConfigSettings) SetPrivateKeyPassphrase(v ModelsSecret)`

SetPrivateKeyPassphrase sets PrivateKeyPassphrase field to given value.

### HasPrivateKeyPassphrase

`func (o *SecretProcessesorInputConfigSettings) HasPrivateKeyPassphrase() bool`

HasPrivateKeyPassphrase returns a boolean if a field has been set.

### GetTenancyOcid

`func (o *SecretProcessesorInputConfigSettings) GetTenancyOcid() string`

GetTenancyOcid returns the TenancyOcid field if non-nil, zero value otherwise.

### GetTenancyOcidOk

`func (o *SecretProcessesorInputConfigSettings) GetTenancyOcidOk() (*string, bool)`

GetTenancyOcidOk returns a tuple with the TenancyOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenancyOcid

`func (o *SecretProcessesorInputConfigSettings) SetTenancyOcid(v string)`

SetTenancyOcid sets TenancyOcid field to given value.


### GetUserOcid

`func (o *SecretProcessesorInputConfigSettings) GetUserOcid() string`

GetUserOcid returns the UserOcid field if non-nil, zero value otherwise.

### GetUserOcidOk

`func (o *SecretProcessesorInputConfigSettings) GetUserOcidOk() (*string, bool)`

GetUserOcidOk returns a tuple with the UserOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserOcid

`func (o *SecretProcessesorInputConfigSettings) SetUserOcid(v string)`

SetUserOcid sets UserOcid field to given value.


### GetLogGroupOcid

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupOcid() string`

GetLogGroupOcid returns the LogGroupOcid field if non-nil, zero value otherwise.

### GetLogGroupOcidOk

`func (o *SecretProcessesorInputConfigSettings) GetLogGroupOcidOk() (*string, bool)`

GetLogGroupOcidOk returns a tuple with the LogGroupOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogGroupOcid

`func (o *SecretProcessesorInputConfigSettings) SetLogGroupOcid(v string)`

SetLogGroupOcid sets LogGroupOcid field to given value.

### HasLogGroupOcid

`func (o *SecretProcessesorInputConfigSettings) HasLogGroupOcid() bool`

HasLogGroupOcid returns a boolean if a field has been set.

### GetLogOcid

`func (o *SecretProcessesorInputConfigSettings) GetLogOcid() string`

GetLogOcid returns the LogOcid field if non-nil, zero value otherwise.

### GetLogOcidOk

`func (o *SecretProcessesorInputConfigSettings) GetLogOcidOk() (*string, bool)`

GetLogOcidOk returns a tuple with the LogOcid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogOcid

`func (o *SecretProcessesorInputConfigSettings) SetLogOcid(v string)`

SetLogOcid sets LogOcid field to given value.

### HasLogOcid

`func (o *SecretProcessesorInputConfigSettings) HasLogOcid() bool`

HasLogOcid returns a boolean if a field has been set.

### GetQueryFilter

`func (o *SecretProcessesorInputConfigSettings) GetQueryFilter() string`

GetQueryFilter returns the QueryFilter field if non-nil, zero value otherwise.

### GetQueryFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetQueryFilterOk() (*string, bool)`

GetQueryFilterOk returns a tuple with the QueryFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryFilter

`func (o *SecretProcessesorInputConfigSettings) SetQueryFilter(v string)`

SetQueryFilter sets QueryFilter field to given value.

### HasQueryFilter

`func (o *SecretProcessesorInputConfigSettings) HasQueryFilter() bool`

HasQueryFilter returns a boolean if a field has been set.

### GetGithubAppInstallationId

`func (o *SecretProcessesorInputConfigSettings) GetGithubAppInstallationId() string`

GetGithubAppInstallationId returns the GithubAppInstallationId field if non-nil, zero value otherwise.

### GetGithubAppInstallationIdOk

`func (o *SecretProcessesorInputConfigSettings) GetGithubAppInstallationIdOk() (*string, bool)`

GetGithubAppInstallationIdOk returns a tuple with the GithubAppInstallationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGithubAppInstallationId

`func (o *SecretProcessesorInputConfigSettings) SetGithubAppInstallationId(v string)`

SetGithubAppInstallationId sets GithubAppInstallationId field to given value.

### HasGithubAppInstallationId

`func (o *SecretProcessesorInputConfigSettings) HasGithubAppInstallationId() bool`

HasGithubAppInstallationId returns a boolean if a field has been set.

### GetGithubClientId

`func (o *SecretProcessesorInputConfigSettings) GetGithubClientId() string`

GetGithubClientId returns the GithubClientId field if non-nil, zero value otherwise.

### GetGithubClientIdOk

`func (o *SecretProcessesorInputConfigSettings) GetGithubClientIdOk() (*string, bool)`

GetGithubClientIdOk returns a tuple with the GithubClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGithubClientId

`func (o *SecretProcessesorInputConfigSettings) SetGithubClientId(v string)`

SetGithubClientId sets GithubClientId field to given value.

### HasGithubClientId

`func (o *SecretProcessesorInputConfigSettings) HasGithubClientId() bool`

HasGithubClientId returns a boolean if a field has been set.

### GetUrl

`func (o *SecretProcessesorInputConfigSettings) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SecretProcessesorInputConfigSettings) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetWebhookTypes

`func (o *SecretProcessesorInputConfigSettings) GetWebhookTypes() []string`

GetWebhookTypes returns the WebhookTypes field if non-nil, zero value otherwise.

### GetWebhookTypesOk

`func (o *SecretProcessesorInputConfigSettings) GetWebhookTypesOk() (*[]string, bool)`

GetWebhookTypesOk returns a tuple with the WebhookTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhookTypes

`func (o *SecretProcessesorInputConfigSettings) SetWebhookTypes(v []string)`

SetWebhookTypes sets WebhookTypes field to given value.

### HasWebhookTypes

`func (o *SecretProcessesorInputConfigSettings) HasWebhookTypes() bool`

HasWebhookTypes returns a boolean if a field has been set.

### GetApiToken

`func (o *SecretProcessesorInputConfigSettings) GetApiToken() ModelsSecret`

GetApiToken returns the ApiToken field if non-nil, zero value otherwise.

### GetApiTokenOk

`func (o *SecretProcessesorInputConfigSettings) GetApiTokenOk() (*ModelsSecret, bool)`

GetApiTokenOk returns a tuple with the ApiToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiToken

`func (o *SecretProcessesorInputConfigSettings) SetApiToken(v ModelsSecret)`

SetApiToken sets ApiToken field to given value.


### GetProviderAlias

`func (o *SecretProcessesorInputConfigSettings) GetProviderAlias() string`

GetProviderAlias returns the ProviderAlias field if non-nil, zero value otherwise.

### GetProviderAliasOk

`func (o *SecretProcessesorInputConfigSettings) GetProviderAliasOk() (*string, bool)`

GetProviderAliasOk returns a tuple with the ProviderAlias field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderAlias

`func (o *SecretProcessesorInputConfigSettings) SetProviderAlias(v string)`

SetProviderAlias sets ProviderAlias field to given value.


### GetProviderType

`func (o *SecretProcessesorInputConfigSettings) GetProviderType() []string`

GetProviderType returns the ProviderType field if non-nil, zero value otherwise.

### GetProviderTypeOk

`func (o *SecretProcessesorInputConfigSettings) GetProviderTypeOk() (*[]string, bool)`

GetProviderTypeOk returns a tuple with the ProviderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderType

`func (o *SecretProcessesorInputConfigSettings) SetProviderType(v []string)`

SetProviderType sets ProviderType field to given value.

### HasProviderType

`func (o *SecretProcessesorInputConfigSettings) HasProviderType() bool`

HasProviderType returns a boolean if a field has been set.

### GetDomainUrl

`func (o *SecretProcessesorInputConfigSettings) GetDomainUrl() string`

GetDomainUrl returns the DomainUrl field if non-nil, zero value otherwise.

### GetDomainUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetDomainUrlOk() (*string, bool)`

GetDomainUrlOk returns a tuple with the DomainUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainUrl

`func (o *SecretProcessesorInputConfigSettings) SetDomainUrl(v string)`

SetDomainUrl sets DomainUrl field to given value.

### HasDomainUrl

`func (o *SecretProcessesorInputConfigSettings) HasDomainUrl() bool`

HasDomainUrl returns a boolean if a field has been set.

### GetInsecureSkipVerify

`func (o *SecretProcessesorInputConfigSettings) GetInsecureSkipVerify() bool`

GetInsecureSkipVerify returns the InsecureSkipVerify field if non-nil, zero value otherwise.

### GetInsecureSkipVerifyOk

`func (o *SecretProcessesorInputConfigSettings) GetInsecureSkipVerifyOk() (*bool, bool)`

GetInsecureSkipVerifyOk returns a tuple with the InsecureSkipVerify field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInsecureSkipVerify

`func (o *SecretProcessesorInputConfigSettings) SetInsecureSkipVerify(v bool)`

SetInsecureSkipVerify sets InsecureSkipVerify field to given value.

### HasInsecureSkipVerify

`func (o *SecretProcessesorInputConfigSettings) HasInsecureSkipVerify() bool`

HasInsecureSkipVerify returns a boolean if a field has been set.

### GetDbInstanceIdentifier

`func (o *SecretProcessesorInputConfigSettings) GetDbInstanceIdentifier() string`

GetDbInstanceIdentifier returns the DbInstanceIdentifier field if non-nil, zero value otherwise.

### GetDbInstanceIdentifierOk

`func (o *SecretProcessesorInputConfigSettings) GetDbInstanceIdentifierOk() (*string, bool)`

GetDbInstanceIdentifierOk returns a tuple with the DbInstanceIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbInstanceIdentifier

`func (o *SecretProcessesorInputConfigSettings) SetDbInstanceIdentifier(v string)`

SetDbInstanceIdentifier sets DbInstanceIdentifier field to given value.


### GetEvaluationContextIdentifier

`func (o *SecretProcessesorInputConfigSettings) GetEvaluationContextIdentifier() string`

GetEvaluationContextIdentifier returns the EvaluationContextIdentifier field if non-nil, zero value otherwise.

### GetEvaluationContextIdentifierOk

`func (o *SecretProcessesorInputConfigSettings) GetEvaluationContextIdentifierOk() (*string, bool)`

GetEvaluationContextIdentifierOk returns a tuple with the EvaluationContextIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvaluationContextIdentifier

`func (o *SecretProcessesorInputConfigSettings) SetEvaluationContextIdentifier(v string)`

SetEvaluationContextIdentifier sets EvaluationContextIdentifier field to given value.

### HasEvaluationContextIdentifier

`func (o *SecretProcessesorInputConfigSettings) HasEvaluationContextIdentifier() bool`

HasEvaluationContextIdentifier returns a boolean if a field has been set.

### GetAuthentication

`func (o *SecretProcessesorInputConfigSettings) GetAuthentication() SailpointEventsAuthConfig`

GetAuthentication returns the Authentication field if non-nil, zero value otherwise.

### GetAuthenticationOk

`func (o *SecretProcessesorInputConfigSettings) GetAuthenticationOk() (*SailpointEventsAuthConfig, bool)`

GetAuthenticationOk returns a tuple with the Authentication field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthentication

`func (o *SecretProcessesorInputConfigSettings) SetAuthentication(v SailpointEventsAuthConfig)`

SetAuthentication sets Authentication field to given value.


### GetSearchDelayMinutes

`func (o *SecretProcessesorInputConfigSettings) GetSearchDelayMinutes() int32`

GetSearchDelayMinutes returns the SearchDelayMinutes field if non-nil, zero value otherwise.

### GetSearchDelayMinutesOk

`func (o *SecretProcessesorInputConfigSettings) GetSearchDelayMinutesOk() (*int32, bool)`

GetSearchDelayMinutesOk returns a tuple with the SearchDelayMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchDelayMinutes

`func (o *SecretProcessesorInputConfigSettings) SetSearchDelayMinutes(v int32)`

SetSearchDelayMinutes sets SearchDelayMinutes field to given value.

### HasSearchDelayMinutes

`func (o *SecretProcessesorInputConfigSettings) HasSearchDelayMinutes() bool`

HasSearchDelayMinutes returns a boolean if a field has been set.

### GetIncludeInactive

`func (o *SecretProcessesorInputConfigSettings) GetIncludeInactive() bool`

GetIncludeInactive returns the IncludeInactive field if non-nil, zero value otherwise.

### GetIncludeInactiveOk

`func (o *SecretProcessesorInputConfigSettings) GetIncludeInactiveOk() (*bool, bool)`

GetIncludeInactiveOk returns a tuple with the IncludeInactive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeInactive

`func (o *SecretProcessesorInputConfigSettings) SetIncludeInactive(v bool)`

SetIncludeInactive sets IncludeInactive field to given value.

### HasIncludeInactive

`func (o *SecretProcessesorInputConfigSettings) HasIncludeInactive() bool`

HasIncludeInactive returns a boolean if a field has been set.

### GetIncludePlannedDeletion

`func (o *SecretProcessesorInputConfigSettings) GetIncludePlannedDeletion() bool`

GetIncludePlannedDeletion returns the IncludePlannedDeletion field if non-nil, zero value otherwise.

### GetIncludePlannedDeletionOk

`func (o *SecretProcessesorInputConfigSettings) GetIncludePlannedDeletionOk() (*bool, bool)`

GetIncludePlannedDeletionOk returns a tuple with the IncludePlannedDeletion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludePlannedDeletion

`func (o *SecretProcessesorInputConfigSettings) SetIncludePlannedDeletion(v bool)`

SetIncludePlannedDeletion sets IncludePlannedDeletion field to given value.

### HasIncludePlannedDeletion

`func (o *SecretProcessesorInputConfigSettings) HasIncludePlannedDeletion() bool`

HasIncludePlannedDeletion returns a boolean if a field has been set.

### GetHostName

`func (o *SecretProcessesorInputConfigSettings) GetHostName() string`

GetHostName returns the HostName field if non-nil, zero value otherwise.

### GetHostNameOk

`func (o *SecretProcessesorInputConfigSettings) GetHostNameOk() (*string, bool)`

GetHostNameOk returns a tuple with the HostName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostName

`func (o *SecretProcessesorInputConfigSettings) SetHostName(v string)`

SetHostName sets HostName field to given value.


### GetInstanceName

`func (o *SecretProcessesorInputConfigSettings) GetInstanceName() string`

GetInstanceName returns the InstanceName field if non-nil, zero value otherwise.

### GetInstanceNameOk

`func (o *SecretProcessesorInputConfigSettings) GetInstanceNameOk() (*string, bool)`

GetInstanceNameOk returns a tuple with the InstanceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceName

`func (o *SecretProcessesorInputConfigSettings) SetInstanceName(v string)`

SetInstanceName sets InstanceName field to given value.


### GetTeamId

`func (o *SecretProcessesorInputConfigSettings) GetTeamId() string`

GetTeamId returns the TeamId field if non-nil, zero value otherwise.

### GetTeamIdOk

`func (o *SecretProcessesorInputConfigSettings) GetTeamIdOk() (*string, bool)`

GetTeamIdOk returns a tuple with the TeamId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeamId

`func (o *SecretProcessesorInputConfigSettings) SetTeamId(v string)`

SetTeamId sets TeamId field to given value.

### HasTeamId

`func (o *SecretProcessesorInputConfigSettings) HasTeamId() bool`

HasTeamId returns a boolean if a field has been set.

### GetAccount

`func (o *SecretProcessesorInputConfigSettings) GetAccount() string`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountOk() (*string, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *SecretProcessesorInputConfigSettings) SetAccount(v string)`

SetAccount sets Account field to given value.


### GetRole

`func (o *SecretProcessesorInputConfigSettings) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *SecretProcessesorInputConfigSettings) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *SecretProcessesorInputConfigSettings) SetRole(v string)`

SetRole sets Role field to given value.


### GetWarehouse

`func (o *SecretProcessesorInputConfigSettings) GetWarehouse() string`

GetWarehouse returns the Warehouse field if non-nil, zero value otherwise.

### GetWarehouseOk

`func (o *SecretProcessesorInputConfigSettings) GetWarehouseOk() (*string, bool)`

GetWarehouseOk returns a tuple with the Warehouse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarehouse

`func (o *SecretProcessesorInputConfigSettings) SetWarehouse(v string)`

SetWarehouse sets Warehouse field to given value.


### GetDatabase

`func (o *SecretProcessesorInputConfigSettings) GetDatabase() string`

GetDatabase returns the Database field if non-nil, zero value otherwise.

### GetDatabaseOk

`func (o *SecretProcessesorInputConfigSettings) GetDatabaseOk() (*string, bool)`

GetDatabaseOk returns a tuple with the Database field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatabase

`func (o *SecretProcessesorInputConfigSettings) SetDatabase(v string)`

SetDatabase sets Database field to given value.


### GetPort

`func (o *SecretProcessesorInputConfigSettings) GetPort() int32`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *SecretProcessesorInputConfigSettings) GetPortOk() (*int32, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *SecretProcessesorInputConfigSettings) SetPort(v int32)`

SetPort sets Port field to given value.

### HasPort

`func (o *SecretProcessesorInputConfigSettings) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetSavedSearchNames

`func (o *SecretProcessesorInputConfigSettings) GetSavedSearchNames() []string`

GetSavedSearchNames returns the SavedSearchNames field if non-nil, zero value otherwise.

### GetSavedSearchNamesOk

`func (o *SecretProcessesorInputConfigSettings) GetSavedSearchNamesOk() (*[]string, bool)`

GetSavedSearchNamesOk returns a tuple with the SavedSearchNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSavedSearchNames

`func (o *SecretProcessesorInputConfigSettings) SetSavedSearchNames(v []string)`

SetSavedSearchNames sets SavedSearchNames field to given value.

### HasSavedSearchNames

`func (o *SecretProcessesorInputConfigSettings) HasSavedSearchNames() bool`

HasSavedSearchNames returns a boolean if a field has been set.

### GetRealm

`func (o *SecretProcessesorInputConfigSettings) GetRealm() string`

GetRealm returns the Realm field if non-nil, zero value otherwise.

### GetRealmOk

`func (o *SecretProcessesorInputConfigSettings) GetRealmOk() (*string, bool)`

GetRealmOk returns a tuple with the Realm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRealm

`func (o *SecretProcessesorInputConfigSettings) SetRealm(v string)`

SetRealm sets Realm field to given value.

### HasRealm

`func (o *SecretProcessesorInputConfigSettings) HasRealm() bool`

HasRealm returns a boolean if a field has been set.

### GetPreSharedKey

`func (o *SecretProcessesorInputConfigSettings) GetPreSharedKey() ModelsSecret`

GetPreSharedKey returns the PreSharedKey field if non-nil, zero value otherwise.

### GetPreSharedKeyOk

`func (o *SecretProcessesorInputConfigSettings) GetPreSharedKeyOk() (*ModelsSecret, bool)`

GetPreSharedKeyOk returns a tuple with the PreSharedKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreSharedKey

`func (o *SecretProcessesorInputConfigSettings) SetPreSharedKey(v ModelsSecret)`

SetPreSharedKey sets PreSharedKey field to given value.


### GetRate

`func (o *SecretProcessesorInputConfigSettings) GetRate() int32`

GetRate returns the Rate field if non-nil, zero value otherwise.

### GetRateOk

`func (o *SecretProcessesorInputConfigSettings) GetRateOk() (*int32, bool)`

GetRateOk returns a tuple with the Rate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRate

`func (o *SecretProcessesorInputConfigSettings) SetRate(v int32)`

SetRate sets Rate field to given value.

### HasRate

`func (o *SecretProcessesorInputConfigSettings) HasRate() bool`

HasRate returns a boolean if a field has been set.

### GetCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) GetCustomTemplate() string`

GetCustomTemplate returns the CustomTemplate field if non-nil, zero value otherwise.

### GetCustomTemplateOk

`func (o *SecretProcessesorInputConfigSettings) GetCustomTemplateOk() (*string, bool)`

GetCustomTemplateOk returns a tuple with the CustomTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) SetCustomTemplate(v string)`

SetCustomTemplate sets CustomTemplate field to given value.

### HasCustomTemplate

`func (o *SecretProcessesorInputConfigSettings) HasCustomTemplate() bool`

HasCustomTemplate returns a boolean if a field has been set.

### GetCertFingerprints

`func (o *SecretProcessesorInputConfigSettings) GetCertFingerprints() []SyslogCertFingerprint`

GetCertFingerprints returns the CertFingerprints field if non-nil, zero value otherwise.

### GetCertFingerprintsOk

`func (o *SecretProcessesorInputConfigSettings) GetCertFingerprintsOk() (*[]SyslogCertFingerprint, bool)`

GetCertFingerprintsOk returns a tuple with the CertFingerprints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertFingerprints

`func (o *SecretProcessesorInputConfigSettings) SetCertFingerprints(v []SyslogCertFingerprint)`

SetCertFingerprints sets CertFingerprints field to given value.

### HasCertFingerprints

`func (o *SecretProcessesorInputConfigSettings) HasCertFingerprints() bool`

HasCertFingerprints returns a boolean if a field has been set.

### GetTailnetId

`func (o *SecretProcessesorInputConfigSettings) GetTailnetId() string`

GetTailnetId returns the TailnetId field if non-nil, zero value otherwise.

### GetTailnetIdOk

`func (o *SecretProcessesorInputConfigSettings) GetTailnetIdOk() (*string, bool)`

GetTailnetIdOk returns a tuple with the TailnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTailnetId

`func (o *SecretProcessesorInputConfigSettings) SetTailnetId(v string)`

SetTailnetId sets TailnetId field to given value.


### GetUserRoleOption

`func (o *SecretProcessesorInputConfigSettings) GetUserRoleOption() TailscaleUserRole`

GetUserRoleOption returns the UserRoleOption field if non-nil, zero value otherwise.

### GetUserRoleOptionOk

`func (o *SecretProcessesorInputConfigSettings) GetUserRoleOptionOk() (*TailscaleUserRole, bool)`

GetUserRoleOptionOk returns a tuple with the UserRoleOption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserRoleOption

`func (o *SecretProcessesorInputConfigSettings) SetUserRoleOption(v TailscaleUserRole)`

SetUserRoleOption sets UserRoleOption field to given value.

### HasUserRoleOption

`func (o *SecretProcessesorInputConfigSettings) HasUserRoleOption() bool`

HasUserRoleOption returns a boolean if a field has been set.

### GetUserTypeOption

`func (o *SecretProcessesorInputConfigSettings) GetUserTypeOption() TailscaleUserType`

GetUserTypeOption returns the UserTypeOption field if non-nil, zero value otherwise.

### GetUserTypeOptionOk

`func (o *SecretProcessesorInputConfigSettings) GetUserTypeOptionOk() (*TailscaleUserType, bool)`

GetUserTypeOptionOk returns a tuple with the UserTypeOption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserTypeOption

`func (o *SecretProcessesorInputConfigSettings) SetUserTypeOption(v TailscaleUserType)`

SetUserTypeOption sets UserTypeOption field to given value.

### HasUserTypeOption

`func (o *SecretProcessesorInputConfigSettings) HasUserTypeOption() bool`

HasUserTypeOption returns a boolean if a field has been set.

### GetStates

`func (o *SecretProcessesorInputConfigSettings) GetStates() []string`

GetStates returns the States field if non-nil, zero value otherwise.

### GetStatesOk

`func (o *SecretProcessesorInputConfigSettings) GetStatesOk() (*[]string, bool)`

GetStatesOk returns a tuple with the States field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStates

`func (o *SecretProcessesorInputConfigSettings) SetStates(v []string)`

SetStates sets States field to given value.

### HasStates

`func (o *SecretProcessesorInputConfigSettings) HasStates() bool`

HasStates returns a boolean if a field has been set.

### GetOperationNames

`func (o *SecretProcessesorInputConfigSettings) GetOperationNames() []string`

GetOperationNames returns the OperationNames field if non-nil, zero value otherwise.

### GetOperationNamesOk

`func (o *SecretProcessesorInputConfigSettings) GetOperationNamesOk() (*[]string, bool)`

GetOperationNamesOk returns a tuple with the OperationNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperationNames

`func (o *SecretProcessesorInputConfigSettings) SetOperationNames(v []string)`

SetOperationNames sets OperationNames field to given value.

### HasOperationNames

`func (o *SecretProcessesorInputConfigSettings) HasOperationNames() bool`

HasOperationNames returns a boolean if a field has been set.

### GetTenantDomain

`func (o *SecretProcessesorInputConfigSettings) GetTenantDomain() string`

GetTenantDomain returns the TenantDomain field if non-nil, zero value otherwise.

### GetTenantDomainOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantDomainOk() (*string, bool)`

GetTenantDomainOk returns a tuple with the TenantDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantDomain

`func (o *SecretProcessesorInputConfigSettings) SetTenantDomain(v string)`

SetTenantDomain sets TenantDomain field to given value.


### GetUserIds

`func (o *SecretProcessesorInputConfigSettings) GetUserIds() []string`

GetUserIds returns the UserIds field if non-nil, zero value otherwise.

### GetUserIdsOk

`func (o *SecretProcessesorInputConfigSettings) GetUserIdsOk() (*[]string, bool)`

GetUserIdsOk returns a tuple with the UserIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserIds

`func (o *SecretProcessesorInputConfigSettings) SetUserIds(v []string)`

SetUserIds sets UserIds field to given value.

### HasUserIds

`func (o *SecretProcessesorInputConfigSettings) HasUserIds() bool`

HasUserIds returns a boolean if a field has been set.

### GetStoryId

`func (o *SecretProcessesorInputConfigSettings) GetStoryId() string`

GetStoryId returns the StoryId field if non-nil, zero value otherwise.

### GetStoryIdOk

`func (o *SecretProcessesorInputConfigSettings) GetStoryIdOk() (*string, bool)`

GetStoryIdOk returns a tuple with the StoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStoryId

`func (o *SecretProcessesorInputConfigSettings) SetStoryId(v string)`

SetStoryId sets StoryId field to given value.

### HasStoryId

`func (o *SecretProcessesorInputConfigSettings) HasStoryId() bool`

HasStoryId returns a boolean if a field has been set.

### GetTenantUrl

`func (o *SecretProcessesorInputConfigSettings) GetTenantUrl() string`

GetTenantUrl returns the TenantUrl field if non-nil, zero value otherwise.

### GetTenantUrlOk

`func (o *SecretProcessesorInputConfigSettings) GetTenantUrlOk() (*string, bool)`

GetTenantUrlOk returns a tuple with the TenantUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantUrl

`func (o *SecretProcessesorInputConfigSettings) SetTenantUrl(v string)`

SetTenantUrl sets TenantUrl field to given value.


### GetActorSid

`func (o *SecretProcessesorInputConfigSettings) GetActorSid() string`

GetActorSid returns the ActorSid field if non-nil, zero value otherwise.

### GetActorSidOk

`func (o *SecretProcessesorInputConfigSettings) GetActorSidOk() (*string, bool)`

GetActorSidOk returns a tuple with the ActorSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActorSid

`func (o *SecretProcessesorInputConfigSettings) SetActorSid(v string)`

SetActorSid sets ActorSid field to given value.

### HasActorSid

`func (o *SecretProcessesorInputConfigSettings) HasActorSid() bool`

HasActorSid returns a boolean if a field has been set.

### GetReplicationStartTime

`func (o *SecretProcessesorInputConfigSettings) GetReplicationStartTime() string`

GetReplicationStartTime returns the ReplicationStartTime field if non-nil, zero value otherwise.

### GetReplicationStartTimeOk

`func (o *SecretProcessesorInputConfigSettings) GetReplicationStartTimeOk() (*string, bool)`

GetReplicationStartTimeOk returns a tuple with the ReplicationStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplicationStartTime

`func (o *SecretProcessesorInputConfigSettings) SetReplicationStartTime(v string)`

SetReplicationStartTime sets ReplicationStartTime field to given value.

### HasReplicationStartTime

`func (o *SecretProcessesorInputConfigSettings) HasReplicationStartTime() bool`

HasReplicationStartTime returns a boolean if a field has been set.

### GetResourceSid

`func (o *SecretProcessesorInputConfigSettings) GetResourceSid() string`

GetResourceSid returns the ResourceSid field if non-nil, zero value otherwise.

### GetResourceSidOk

`func (o *SecretProcessesorInputConfigSettings) GetResourceSidOk() (*string, bool)`

GetResourceSidOk returns a tuple with the ResourceSid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceSid

`func (o *SecretProcessesorInputConfigSettings) SetResourceSid(v string)`

SetResourceSid sets ResourceSid field to given value.

### HasResourceSid

`func (o *SecretProcessesorInputConfigSettings) HasResourceSid() bool`

HasResourceSid returns a boolean if a field has been set.

### GetStreams

`func (o *SecretProcessesorInputConfigSettings) GetStreams() []string`

GetStreams returns the Streams field if non-nil, zero value otherwise.

### GetStreamsOk

`func (o *SecretProcessesorInputConfigSettings) GetStreamsOk() (*[]string, bool)`

GetStreamsOk returns a tuple with the Streams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStreams

`func (o *SecretProcessesorInputConfigSettings) SetStreams(v []string)`

SetStreams sets Streams field to given value.

### HasStreams

`func (o *SecretProcessesorInputConfigSettings) HasStreams() bool`

HasStreams returns a boolean if a field has been set.

### GetSeverityFilter

`func (o *SecretProcessesorInputConfigSettings) GetSeverityFilter() []string`

GetSeverityFilter returns the SeverityFilter field if non-nil, zero value otherwise.

### GetSeverityFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetSeverityFilterOk() (*[]string, bool)`

GetSeverityFilterOk returns a tuple with the SeverityFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverityFilter

`func (o *SecretProcessesorInputConfigSettings) SetSeverityFilter(v []string)`

SetSeverityFilter sets SeverityFilter field to given value.

### HasSeverityFilter

`func (o *SecretProcessesorInputConfigSettings) HasSeverityFilter() bool`

HasSeverityFilter returns a boolean if a field has been set.

### GetStatusFilter

`func (o *SecretProcessesorInputConfigSettings) GetStatusFilter() []string`

GetStatusFilter returns the StatusFilter field if non-nil, zero value otherwise.

### GetStatusFilterOk

`func (o *SecretProcessesorInputConfigSettings) GetStatusFilterOk() (*[]string, bool)`

GetStatusFilterOk returns a tuple with the StatusFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusFilter

`func (o *SecretProcessesorInputConfigSettings) SetStatusFilter(v []string)`

SetStatusFilter sets StatusFilter field to given value.

### HasStatusFilter

`func (o *SecretProcessesorInputConfigSettings) HasStatusFilter() bool`

HasStatusFilter returns a boolean if a field has been set.

### GetCloudProvider

`func (o *SecretProcessesorInputConfigSettings) GetCloudProvider() string`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *SecretProcessesorInputConfigSettings) GetCloudProviderOk() (*string, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *SecretProcessesorInputConfigSettings) SetCloudProvider(v string)`

SetCloudProvider sets CloudProvider field to given value.


### GetEnrichDetails

`func (o *SecretProcessesorInputConfigSettings) GetEnrichDetails() bool`

GetEnrichDetails returns the EnrichDetails field if non-nil, zero value otherwise.

### GetEnrichDetailsOk

`func (o *SecretProcessesorInputConfigSettings) GetEnrichDetailsOk() (*bool, bool)`

GetEnrichDetailsOk returns a tuple with the EnrichDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnrichDetails

`func (o *SecretProcessesorInputConfigSettings) SetEnrichDetails(v bool)`

SetEnrichDetails sets EnrichDetails field to given value.

### HasEnrichDetails

`func (o *SecretProcessesorInputConfigSettings) HasEnrichDetails() bool`

HasEnrichDetails returns a boolean if a field has been set.

### GetWithPayload

`func (o *SecretProcessesorInputConfigSettings) GetWithPayload() bool`

GetWithPayload returns the WithPayload field if non-nil, zero value otherwise.

### GetWithPayloadOk

`func (o *SecretProcessesorInputConfigSettings) GetWithPayloadOk() (*bool, bool)`

GetWithPayloadOk returns a tuple with the WithPayload field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWithPayload

`func (o *SecretProcessesorInputConfigSettings) SetWithPayload(v bool)`

SetWithPayload sets WithPayload field to given value.

### HasWithPayload

`func (o *SecretProcessesorInputConfigSettings) HasWithPayload() bool`

HasWithPayload returns a boolean if a field has been set.

### GetCustomerId

`func (o *SecretProcessesorInputConfigSettings) GetCustomerId() string`

GetCustomerId returns the CustomerId field if non-nil, zero value otherwise.

### GetCustomerIdOk

`func (o *SecretProcessesorInputConfigSettings) GetCustomerIdOk() (*string, bool)`

GetCustomerIdOk returns a tuple with the CustomerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomerId

`func (o *SecretProcessesorInputConfigSettings) SetCustomerId(v string)`

SetCustomerId sets CustomerId field to given value.

### HasCustomerId

`func (o *SecretProcessesorInputConfigSettings) HasCustomerId() bool`

HasCustomerId returns a boolean if a field has been set.

### GetAssetStatus

`func (o *SecretProcessesorInputConfigSettings) GetAssetStatus() []WizAssetStatus`

GetAssetStatus returns the AssetStatus field if non-nil, zero value otherwise.

### GetAssetStatusOk

`func (o *SecretProcessesorInputConfigSettings) GetAssetStatusOk() (*[]WizAssetStatus, bool)`

GetAssetStatusOk returns a tuple with the AssetStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetStatus

`func (o *SecretProcessesorInputConfigSettings) SetAssetStatus(v []WizAssetStatus)`

SetAssetStatus sets AssetStatus field to given value.

### HasAssetStatus

`func (o *SecretProcessesorInputConfigSettings) HasAssetStatus() bool`

HasAssetStatus returns a boolean if a field has been set.

### GetDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) GetDetectionMethod() []WizDetectionMethod`

GetDetectionMethod returns the DetectionMethod field if non-nil, zero value otherwise.

### GetDetectionMethodOk

`func (o *SecretProcessesorInputConfigSettings) GetDetectionMethodOk() (*[]WizDetectionMethod, bool)`

GetDetectionMethodOk returns a tuple with the DetectionMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) SetDetectionMethod(v []WizDetectionMethod)`

SetDetectionMethod sets DetectionMethod field to given value.

### HasDetectionMethod

`func (o *SecretProcessesorInputConfigSettings) HasDetectionMethod() bool`

HasDetectionMethod returns a boolean if a field has been set.

### GetVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) GetVendorSeverity() []WizVendorSeverity`

GetVendorSeverity returns the VendorSeverity field if non-nil, zero value otherwise.

### GetVendorSeverityOk

`func (o *SecretProcessesorInputConfigSettings) GetVendorSeverityOk() (*[]WizVendorSeverity, bool)`

GetVendorSeverityOk returns a tuple with the VendorSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) SetVendorSeverity(v []WizVendorSeverity)`

SetVendorSeverity sets VendorSeverity field to given value.

### HasVendorSeverity

`func (o *SecretProcessesorInputConfigSettings) HasVendorSeverity() bool`

HasVendorSeverity returns a boolean if a field has been set.

### GetAccountInfo

`func (o *SecretProcessesorInputConfigSettings) GetAccountInfo() string`

GetAccountInfo returns the AccountInfo field if non-nil, zero value otherwise.

### GetAccountInfoOk

`func (o *SecretProcessesorInputConfigSettings) GetAccountInfoOk() (*string, bool)`

GetAccountInfoOk returns a tuple with the AccountInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountInfo

`func (o *SecretProcessesorInputConfigSettings) SetAccountInfo(v string)`

SetAccountInfo sets AccountInfo field to given value.


### GetGatewayEntityId

`func (o *SecretProcessesorInputConfigSettings) GetGatewayEntityId() string`

GetGatewayEntityId returns the GatewayEntityId field if non-nil, zero value otherwise.

### GetGatewayEntityIdOk

`func (o *SecretProcessesorInputConfigSettings) GetGatewayEntityIdOk() (*string, bool)`

GetGatewayEntityIdOk returns a tuple with the GatewayEntityId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGatewayEntityId

`func (o *SecretProcessesorInputConfigSettings) SetGatewayEntityId(v string)`

SetGatewayEntityId sets GatewayEntityId field to given value.

### HasGatewayEntityId

`func (o *SecretProcessesorInputConfigSettings) HasGatewayEntityId() bool`

HasGatewayEntityId returns a boolean if a field has been set.

### GetSubDomain

`func (o *SecretProcessesorInputConfigSettings) GetSubDomain() string`

GetSubDomain returns the SubDomain field if non-nil, zero value otherwise.

### GetSubDomainOk

`func (o *SecretProcessesorInputConfigSettings) GetSubDomainOk() (*string, bool)`

GetSubDomainOk returns a tuple with the SubDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubDomain

`func (o *SecretProcessesorInputConfigSettings) SetSubDomain(v string)`

SetSubDomain sets SubDomain field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


