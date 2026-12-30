

# SecretProcessesorInputConfigSettings


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**apiKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from. If not specified, data from 6 months ago up till now from zoom is fetched on the first sync. All syncs thereafter will be incremental. |  [optional] |
|**baseUrl** | **String** | The base URL of your Workato instance. This varies by region (e.g., https://www.workato.com for US, https://app.eu.workato.com for EU, https://app.sg.workato.com for Singapore). |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |
|**actionFilter** | **String** | Filter activity log entries by action type, e.g. closed, ignored, adjust_severity. |  [optional] |
|**clientId** | **String** | OAuth2 Client ID for authenticating with the Workiva API |  |
|**cloudId** | **String** | This is your cloudID in atlassian.  To get it visit https://&lt;domain&gt;.atlassian.net/_edge/tenant_info |  [optional] |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**repositoryId** | **String** | RepositoryID is an optional Aikido repository ID to scope results. |  [optional] |
|**search** | **String** | Free-text search term to filter activity log entries. |  [optional] |
|**userTypeFilter** | **String** | Filter activity log entries by the type of user who performed the action. Allowed values: all, user_only, aikido_only. |  [optional] |
|**cron** | **String** | Cron expression to schedule the data collection. |  |
|**filterCodeRepoId** | **String** | Filter issues to only those belonging to a given code repo. |  [optional] |
|**filterContainerRepoId** | **String** | Filter issues to only those belonging to a given container repo. |  [optional] |
|**filterIssueType** | **String** | Filter issues by issue type (vulnerability category), e.g. open_source, leaked_secret, sast. |  [optional] |
|**filterLanguage** | **String** | Filter issues by programming language, e.g. JS, GO, PY. |  [optional] |
|**filterSeverity** | **String** | Filter issues by severity. Allowed values: critical, high, medium, low. |  [optional] |
|**filterStatus** | **String** | Filter issues by status. Allowed values: all, open, ignored, snoozed, closed. Defaults to all. |  [optional] |
|**project** | **String** | The GCP project ID containing the BigQuery dataset |  |
|**service** | **String** | Service to query events for. |  |
|**clientSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**clusterResourceId** | **String** |  |  [optional] |
|**logCategory** | [**LogCategoryEnum**](#LogCategoryEnum) |  |  |
|**source** | **SnowflakeAuthenticationLogsSource** |  |  |
|**tenantId** | **String** | The Azure Entra ID tenant (directory) ID. |  |
|**types** | **List&lt;String&gt;** | Types restricts which indicator types are emitted; empty emits all types. |  [optional] |
|**auth** | [**ZendeskAuditLogsAuthConfig**](ZendeskAuditLogsAuthConfig.md) |  |  |
|**authUrl** | **String** | Anaplan authentication host for your region. Defaults to https://auth.anaplan.com. |  [optional] |
|**eventType** | **String** | Only includes events of a specific event type: https://www.twilio.com/docs/usage/monitor-events#event-types |  [optional] |
|**organizationIds** | **List&lt;String&gt;** | List of Anthropic organization IDs to fetch projects for. If not specified, projects for all organizations accessible by the provided access key will be fetched. |  [optional] |
|**intervalSeconds** | **Integer** | Time interval in seconds between consecutive GraphQL API calls |  [optional] |
|**auditLogLevel** | **ArmorcodeAuditLogsAuditLogLevel** |  |  |
|**email** | **String** | Email address to use to authenticate with Google Cloud (required for service_account auth). |  |
|**audience** | **String** | Audience identifies the resource server that should accept and validate the token For example - https://demo-dev.us.auth0.com/api/v2/ |  |
|**authType** | **String** | Authentication type (service_account or oauth) |  |
|**host** | **String** | The API hostname for your Duo Security integration. |  |
|**authConfig** | [**RunzeroAuthConfig**](RunzeroAuthConfig.md) |  |  [optional] |
|**region** | **String** | Region selects the Veracode API endpoint. Must be \&quot;US\&quot; or \&quot;EU\&quot;. |  |
|**resourceTypes** | **List&lt;String&gt;** | The list of AWS Config resource types to query (e.g. \&quot;AWS::EC2::Instance\&quot;). |  |
|**roleArn** | **String** | The ARN of the IAM role to assume for accessing the SQS queue. |  [optional] |
|**severity** | [**SeverityEnum**](#SeverityEnum) | Optional filter: only collect detections of this severity. The API accepts one severity per request. |  [optional] |
|**accounts** | [**List&lt;AwsIamAliasesAccount&gt;**](AwsIamAliasesAccount.md) | List of AWS accounts to fetch IAM aliases from |  [optional] |
|**childType** | **TypesChildType** |  |  [optional] |
|**parentId** | **String** | Parent ID to list children for |  [optional] |
|**bucket** | **String** | Name of the S3 bucket that receives Redshift audit logs. |  |
|**compression** | [**CompressionEnum**](#CompressionEnum) | Compression format of the objects |  |
|**format** | [**FormatEnum**](#FormatEnum) | File format of the objects |  |
|**keyFilter** | [**KeyFilterKeyFilter**](KeyFilterKeyFilter.md) |  |  [optional] |
|**partitionFormat** | [**PartitionFormatEnum**](#PartitionFormatEnum) | Partition format of your bucket. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), or simple date (&#39;2024/01/01&#39;). |  |
|**prefix** | **String** | Prefix of the audit log keys, up to (but not including) the date partition — e.g. \&quot;AWSLogs/123456789012/redshift/us-east-1\&quot;. If you configured a custom S3 key prefix for audit logging, include it here. |  [optional] |
|**recordLocation** | **String** | JSONPath location of the records array in the GraphQL response |  [optional] |
|**schema** | **String** | The schema within the Snowflake database where the target table resides. |  |
|**disableBodyInlining** | **Boolean** | Off by default so a zero value inlines bodies. |  [optional] |
|**maxInlineBodyBytes** | **Integer** | 0 means defaultMaxInlineBodyBytes. |  [optional] |
|**queueUrl** | **String** | The URL of the SQS queue to poll for messages. |  |
|**useFips** | **Boolean** | UseFips routes SQS/S3/STS traffic to FIPS 140-2 endpoints (GovCloud). |  [optional] |
|**usesSns** | **Boolean** |  |  [optional] |
|**withMetadata** | **Boolean** | Whether to annotate each record with its source bucket/object/generation under &#x60;_monad_metadata&#x60;. |  [optional] |
|**chunkingMode** | **AwsSqsS3CloudtrailChunkingMode** |  |  [optional] |
|**excludeDigestFiles** | **Boolean** | ExcludeDigestFiles skips keys containing \&quot;/CloudTrail-Digest/\&quot; (hash signatures, not events). |  [optional] |
|**correlationId** | **String** | The correlation ID of the log |  [optional] |
|**resourceGroupName** | **String** | The name of the resource group containing the virtual network |  [optional] |
|**resourceProvider** | **String** | The provider of the resource |  [optional] |
|**resourceUri** | **String** | The URI of the resource |  [optional] |
|**subscriptionId** | **String** | The Pub/Sub subscription name to pull messages from. |  [optional] |
|**accountUrl** | **String** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. |  [optional] |
|**container** | **String** | A container organizes a set of blobs, similar to a directory in a file system. |  [optional] |
|**partitionFormatTemplate** | **String** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. |  [optional] |
|**consumerGroup** | **String** |  |  |
|**eventHubName** | **String** | The name of the specific Event Hub to consume from |  [optional] |
|**eventHubNamespace** | **String** | The fully qualified namespace URL (e.g., &#x60;your-namespace.servicebus.windows.net&#x60;) |  [optional] |
|**lookbackDuration** | **String** | Initial lookback duration for first sync (e.g., \&quot;24h\&quot;, \&quot;168h\&quot;). Respects API retention limits. |  [optional] |
|**storageAccountUrl** | **String** | The Azure storage account URL where flow logs are stored |  [optional] |
|**virtualNetworkName** | **String** | The name of the virtual network for which flow logs are being collected |  [optional] |
|**ingestionLagSeconds** | **Integer** |  |  [optional] |
|**logGroupName** | **String** |  |  [optional] |
|**dataset** | **String** | The BigQuery dataset ID containing the table |  [optional] |
|**query** | **String** | Optional custom query to use instead of table (must include timestamp_column) |  |
|**table** | **String** | The name of the table in Snowflake to query data from. |  [optional] |
|**timestampColumn** | **String** | The column containing timestamp values used for incremental loading |  |
|**importHistoricalData** | **Boolean** | On the first sync, also import up to 14 days of historical events (Box&#39;s streaming retention limit). Off by default, and existing pipelines running are not affected. For older data, use Box Reports: https://docs.box.com/en/box-admin-tools/reporting-and-insights/using-reports. |  [optional] |
|**filterTerm** | **String** | Limits the results to only users whose name or login start with the search term. |  [optional] |
|**organizationId** | **String** | The Workiva organization ID to fetch activity logs from |  |
|**hostname** | **String** | The Brinqa environment hostname (e.g., \&quot;ssb.brinqa.net\&quot;) |  [optional] |
|**orgSlug** | **String** | The ID or slug of the organization |  |
|**enablePagination** | **Boolean** | Enable pagination support |  [optional] |
|**graphqlQuery** | **String** | The GraphQL query to execute against the endpoint to fetch data |  [optional] |
|**hasNextPagePath** | **String** | JSONPath location to check if there are more pages |  [optional] |
|**paginationCursorPath** | **String** | JSONPath location for pagination cursor/token |  [optional] |
|**variables** | [**List&lt;MonadGraphqlInputVariable&gt;**](MonadGraphqlInputVariable.md) | GraphQL query variables to pass with each request |  [optional] |
|**accountId** | **String** | Account ID for the input |  |
|**assetTypes** | **List&lt;WizAssetType&gt;** | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. |  |
|**resourceNames** | **List&lt;String&gt;** | The resources to query logs from. |  [optional] |
|**endpointUrl** | **String** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. |  |
|**result** | **List&lt;WizResult&gt;** | Result types for Wiz. Ex: &#39;PASSED&#39;, &#39;FAILED&#39;, &#39;ERROR&#39;, &#39;NOT ASSESSED&#39;. |  [optional] |
|**status** | **List&lt;WizStatus&gt;** | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. |  [optional] |
|**enableProtoPayloadParsing** | **Boolean** | Enables automatic parsing of embedded protocol buffer payloads within the input. |  [optional] |
|**filter** | [**CognitoUsersFilter**](CognitoUsersFilter.md) |  |  [optional] |
|**cloudPlatform** | **List&lt;WizCloudPlatform&gt;** | Cloud Platform types for Wiz. Ex: &#39;AWS&#39;, &#39;AZURE&#39;, &#39;GCP&#39;. |  [optional] |
|**entityType** | **List&lt;WizEntityType&gt;** | Entity types for Wiz. |  |
|**fullSnapshot** | **Boolean** | Re-fetch every resource of the selected entity types on each sync instead of only resources updated since the last sync. |  [optional] |
|**interval** | **Integer** | How often to check for new alerts in seconds |  [optional] |
|**identityProviders** | **List&lt;String&gt;** | Optional list of identity provider types to filter events by (e.g., \&quot;nonidentity\&quot;, \&quot;onetimepin\&quot;). If empty, all events are returned. |  [optional] |
|**zoneIds** | **List&lt;String&gt;** | List of zone IDs (for zone-level rulesets). If empty and AccountID is not specified, fetches from all zones. |  [optional] |
|**includeBotFields** | **Boolean** | Include Bot Management fields (requires Enterprise plan with Bot Management add-on) |  [optional] |
|**zoneId** | **String** | Cloudflare Zone ID |  [optional] |
|**fields** | **List&lt;String&gt;** | Fields to include in the query. Leave empty to use default curated list. Only fields available to your account will be included (validated against API). Maximum 50 fields due to API constraints. |  [optional] |
|**excludeCdnCgi** | **Boolean** | Exclude connections to Cloudflare /cdn-cgi paths. Default: true |  [optional] |
|**excludeIssueType** | **List&lt;String&gt;** | Filter to exclude specific issue types. Applied after the include filter. |  [optional] |
|**excludeSeverity** | **List&lt;String&gt;** | Filter to exclude specific severity levels. Applied after the include filter. |  [optional] |
|**issueType** | **String** | IssueType to filter issues by type e.g. issue, incident, etc. |  [optional] |
|**filterMyScans** | **Boolean** | Filter to only show scans created by the current API token |  [optional] |
|**organization** | **String** | Your GitHub organization name |  [optional] |
|**backfillEndTime** | **String** | Objects uploaded after this time are not read. Empty means continuous ingestion. |  [optional] |
|**logGroupNamePrefix** | **String** | Value to filter log groups whose name starts with the provided prefix. |  [optional] |
|**alertStatus** | [**AlertStatusEnum**](#AlertStatusEnum) | Filter by alert status (active, cleared) |  [optional] |
|**parentEntityId** | **String** | The system-generated ID of the parent entity that is associated with the primary entity affected by the alert. |  [optional] |
|**parentEntityType** | **String** | The system-generated name of the parent entity that is associated with the primary entity affected by the alert. |  [optional] |
|**orgId** | **String** | Neat Pulse organisation ID (path parameter). An API key is bound to exactly one org, so this must be supplied per input instance. |  |
|**userPoolId** | **String** | User Pool ID to extract users from |  [optional] |
|**bootstrapServers** | **List&lt;String&gt;** |  |  |
|**startOffset** | **KafkabaseStartOffset** |  |  [optional] |
|**topic** | **String** | Pub/Sub topic to subscribe to |  |
|**apiKeyId** | **String** | API Key ID for authentication |  |
|**domainName** | **String** | TODO: Name of domain added on Polymer Hub portal |  |
|**actorType** | **String** | Type of actor. Ex: &#39;APT&#39;, &#39;eCrime&#39;, &#39;Hacktivist&#39;, &#39;Insider Threat&#39;, &#39;Nation-State&#39;, &#39;Unknown&#39;, &#39;Other&#39;, etc. Select &#39;None&#39; for no preference. |  [optional] |
|**cloudType** | **String** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. |  [optional] |
|**sort** | **String** | Order fields in ascending or descending order. Ex: &#39;created_date|asc&#39;, &#39;created_date|desc&#39;. |  [optional] |
|**targetIndustries** | **String** | Industries targeted by the actor. Ex: &#39;Financial&#39;, &#39;Healthcare&#39;, &#39;Energy&#39;, &#39;Government&#39;, &#39;Manufacturing&#39;, &#39;Technology&#39;, etc. Select &#39;None&#39; for no preference. |  [optional] |
|**awsQueueUrl** | **String** | AWS SQS queue URL provided to you by the CrowdStrike Falcon console |  |
|**awsRegionName** | **String** | Name of the region where the queue resides |  |
|**awsS3Url** | **String** | The URL of the S3 bucket |  |
|**visibilityTimeout** | **Integer** | Time in seconds before a message is returned back to the SQS queue |  [optional] |
|**environment** | [**EnvironmentEnum**](#EnvironmentEnum) | Method environment to connect to: production, sandbox, or development; empty means production. |  |
|**userId** | **String** | ID of the user to harvest audit logs for |  |
|**applicationKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**indexes** | **List&lt;String&gt;** | Log indexes to search; empty searches all indexes. |  [optional] |
|**site** | [**SiteEnum**](#SiteEnum) | Datadog site the organization is hosted on. |  |
|**category** | [**CategoryEnum**](#CategoryEnum) | The Category of logs to query |  |
|**fieldOption** | **TailscaleDeviceFields** |  |  |
|**secret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**alertTypes** | **List&lt;String&gt;** | AlertTypes optionally restricts collection to specific DTM alert types. Empty collects every type. Sent as repeated &#x60;alert_type&#x60; query params. The values carry spaces, so each is single-quoted in the oneof tag. |  [optional] |
|**includeDocuments** | **Boolean** | IncludeDocuments inlines the matched document, labels and topics on every alert (&#x60;refs&#x3D;true&#x60;). Off by default: documents are ~44x the payload (~54KB vs ~1.2KB per alert, measured against the live API), which is real money in a per-GB-billed destination. |  [optional] |
|**mscoreGte** | **Integer** | MScoreGTE only collects alerts whose indicator mscore is at or above this value (0-100). 0/unset applies no mscore filter. |  [optional] |
|**severities** | **List&lt;WizIssueSeverity&gt;** | @Description Filter Issues according to Control severity |  [optional] |
|**statuses** | **List&lt;String&gt;** | Statuses optionally restricts collection to alerts in specific workflow states. Empty collects every status. |  [optional] |
|**truncate** | **Integer** | Truncate caps the length of document fields. Only meaningful alongside IncludeDocuments; the API ignores it when documents are not inlined. |  [optional] |
|**clusterName** | **String** | The name of the GKE cluster. |  |
|**namespace** | **String** | Your Endor Labs organization namespace (e.g., \&quot;your-org\&quot;) |  |
|**ingestionDelay** | **Integer** | Seconds to hold back the newest records, so records that become searchable late are not skipped. Unset or 0 uses the default of 900. |  [optional] |
|**workspaceId** | **String** | The workspace ID of the Log Analytics workspace |  |
|**appName** | **String** | The application name the connector uses to connect to the CrowdStrike data stream. It&#39;s important that this name is unique to avoid conflicts with other applications connecting to the same stream. You&#39;re advised to use a unique identifier for this application. For example, if you have 2 stream input connections they should not both share the same name. |  [optional] |
|**cloud** | **String** | Your cloud type for CrowdStrike. Ex: &#39;autodiscover&#39;, &#39;us-1&#39;, &#39;us-2&#39;, &#39;eu-1&#39;, &#39;us-gov-1&#39;. |  [optional] |
|**memberCid** | **String** | In environments where an entity (like an MSSP) manages security for multiple clients, each client is typically assigned a unique CID. This identifier allows the managing entity to access and operate within the specific customer&#39;s environment. This is crucial for scenarios where operational isolation between different clients&#39; data and configurations is necessary. |  [optional] |
|**password** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**username** | **String** | Username of Oracle Cloud service user with permissions to access the resource |  |
|**pool** | **String** | Optional environment pool suffix (e.g. \&quot;dev-10\&quot;). Leave empty for production. |  [optional] |
|**tenant** | **String** | Your SailPoint tenant subdomain (the part before the SailPoint API domain) |  |
|**userRoles** | **List&lt;String&gt;** | User roles injected into the \&quot;Fnx-Header\&quot; identity blob, e.g. {\&quot;identity\&quot;:{\&quot;userRoles\&quot;:[\&quot;partner_myapp\&quot;]}}. The role must have read access to the target endpoint on the tenant. |  |
|**fetchResponses** | **Boolean** | When true, for each msgRq record the input issues a follow-up GET /model/v1/msgRs/{_Id} and attaches the response payload as an embedded \&quot;msgRs\&quot; field on the emitted record. Defaults to false |  [optional] |
|**recordType** | **String** | The type of record to generate |  |
|**fleetUrl** | **String** | URL of the Fleet DM instance |  |
|**repo** | **String** | The name of the repository. |  |
|**maxJobExecutionHours** | **Integer** | Maximum workflow run duration (hours) to guarantee log capture for. Any completed run with (updated_at - created_at) &lt;&#x3D; this value will have its logs captured. Range 1-12. Defaults to 2. |  [optional] |
|**owner** | **String** | The owner of the repository (user or organization). |  |
|**scope** | [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  |  [optional] |
|**webhookSecret** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**repoPath** | **String** |  |  [optional] |
|**actions** | **List&lt;String&gt;** | Filter by specific actions. Use wildcards for broader matches (e.g., repo.*) |  [optional] |
|**actor** | **String** | Filter by the username that initiated the action |  [optional] |
|**country** | **String** | Filter by actor&#39;s country code (e.g., US) |  [optional] |
|**enterprise** | **String** | Your GitHub enterprise slug or ID |  [optional] |
|**include** | **String** | Event types to include. web: Gets all web (non-git) events. git: Gets git events. all: Gets both. |  [optional] |
|**repository** | **String** | Filter by repository (format: org-name/repo-name) |  [optional] |
|**user** | **String** | The username of the Snowflake account used to establish the connection. |  |
|**botActionsOnly** | **Boolean** | When true, only return events initiated by the Copilot bot (actor:Copilot). When false, return all Copilot events regardless of actor. |  [optional] |
|**personalAccessToken** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**state** | **String** | State to filter issues by e.g. opened, closed |  [optional] |
|**confidential** | **Boolean** | Confidential to filter issues by confidentiality status. Confidential &#x3D; true means only show confidential issues. |  [optional] |
|**gitlabUrl** | **String** | GitLab URL (for Custom-Urls when self hosting. Defaults to https://gitlab.com.) |  |
|**projectId** | **String** | The GCP project ID that contains the Pub/Sub subscription. |  |
|**withLabelDetails** | **Boolean** | Include label details in the response |  [optional] |
|**location** | **String** | The GCP location (region or zone) where the GKE cluster runs, e.g. us-central1. |  |
|**disablePerUserInsight** | **Boolean** | If true, suppresses the generation of per-user Insights in the response. Default is false. |  [optional] |
|**instance** | **String** | The Glean instance name (e.g. mycompany for mycompany-be.glean.com) |  [optional] |
|**bucketName** | **String** | The name of the Google Cloud Storage bucket to use |  |
|**credentialsJson** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**subscription** | **String** | The Pub/Sub subscription receiving the bucket&#39;s notifications: an ID or projects/{project}/subscriptions/{id}. |  |
|**analyzerArn** | **String** | The [ARN of the analyzer] to retrieve findings from. |  [optional] |
|**filters** | [**List&lt;SecurityGroupsFilter&gt;**](SecurityGroupsFilter.md) | Filters for the security groups |  [optional] |
|**epmHost** | **String** | Region-specific Idira (formerly CyberArk EPM) API hostname. Used as the base URL for all EPM API calls. |  |
|**identityHost** | **String** | CyberArk Identity tenant hostname Used as the base URL for the OAuth2 client_credentials token exchange. |  |
|**oauthAppId** | **String** | OAuth application ID configured on the Identity tenant. Sent as the trailing segment of the token URL, e.g. &#x60;EPMAuditforMicrosoftSentinel&#x60;. |  |
|**setIds** | **List&lt;String&gt;** | Optional list of EPM Set IDs to fetch events for. When empty, all Sets visible to the authenticated user are enumerated via /Sets. |  [optional] |
|**eventTypes** | **List&lt;String&gt;** | Audit event types to collect, matched against the record&#39;s &#x60;type&#x60; field. A trailing &#x60;*&#x60; matches a family. Empty collects every audit event in the compartment. |  |
|**alertType** | **String** | Filter by alert type (e.g., policy_violated, tag_conflict) |  [optional] |
|**embed** | **String** | Embed related resources in the data returned (e.g., read-consolidated-alert) |  [optional] |
|**primaryEntityType** | **String** | Filter by primary entity type (e.g., aws_ebs_volume, vmware_vm) |  [optional] |
|**primaryEntityValue** | **String** | Filter by primary entity value (contains search) |  [optional] |
|**gtiScore** | **Integer** | GTIScore is the minimum GTI score (0-100) an IOC must have to be collected. 0/unset means the default of 80 (score 0 &#x3D; no filter would defeat the point of a high-confidence feed). |  [optional] |
|**auditId** | **String** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. |  |
|**siemKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**controlIds** | **List&lt;String&gt;** | @Description Filter Issues created by specific control IDs |  [optional] |
|**hasNote** | **WizNoteFilter** |  |  [optional] |
|**hasRemediation** | **WizRemediationFilter** |  |  [optional] |
|**hasServiceTicket** | **WizServiceTicketFilter** |  |  [optional] |
|**issueIds** | **List&lt;String&gt;** | @Description Filter only Issues that match these specific IDs |  [optional] |
|**issueTypes** | **List&lt;WizIssueType&gt;** | @Description Filter by Issue type |  [optional] |
|**projectIds** | **List&lt;String&gt;** | The GCP project IDs hosting Looker Core instances. |  |
|**relatedEntityId** | **String** | @Description Filter by related entity ids |  [optional] |
|**resolutionReasons** | **List&lt;WizResolutionReason&gt;** | @Description Filter Issues by resolution reason |  [optional] |
|**riskEqualsAll** | **List&lt;WizRiskType&gt;** | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name @Description All specified risks must be present |  [optional] |
|**riskEqualsAny** | **List&lt;WizRiskType&gt;** | @Description Filters Issues by risk type according to Wiz-defined types of risk @Description Use the risk ID and not the risk name |  [optional] |
|**searchQuery** | **String** | @Description Free text search on Issue title or object name @Description Returns NULL if no match is found |  [optional] |
|**securityScan** | **String** | @Description Filter by security scan source |  [optional] |
|**stackLayers** | **List&lt;WizStackLayer&gt;** | @Description Filter Issues from specific stack layers |  [optional] |
|**tenantDataCenter** | **String** | DataCenter represents the tenant&#39;s data center location. Enter a tenant data center, e.g., \&quot;us1\&quot;, \&quot;us2\&quot;, \&quot;us3\&quot; |  |
|**sections** | **List&lt;String&gt;** | Inventory sections to request from Jamf Pro. Leave empty to use a security-focused default set. |  [optional] |
|**domain** | **String** | Teleport proxy address (e.g., teleport.example.com:443). |  |
|**securityConfig** | [**KafkabaseSecurityConfig**](KafkabaseSecurityConfig.md) |  |  [optional] |
|**kmsType** | **KmsKMSTtype** |  |  [optional] |
|**auditLogTypes** | **List&lt;String&gt;** | Filter audit logs by type(s). Available types: approval_requests, devices, endpoints, extensions, firewall. Leave empty to fetch all types. |  [optional] |
|**inputMode** | **LogEventsStreamInputMode** |  |  |
|**logCategories** | **List&lt;String&gt;** | The audit log categories to ingest. |  |
|**accountType** | [**AccountTypeEnum**](#AccountTypeEnum) | Which account type to snapshot: \&quot;all\&quot;, \&quot;ach\&quot;, or \&quot;liability\&quot;. An empty value defaults to \&quot;liability\&quot; in Init; \&quot;all\&quot; omits the type filter. |  [optional] |
|**resourceType** | [**ResourceTypeEnum**](#ResourceTypeEnum) | Only collect events for this resource type; empty or \&quot;all\&quot; collects every type. |  [optional] |
|**accountName** | **String** | The name of the Azure Storage account (e.g., &#x60;mystorageaccount&#x60;). |  [optional] |
|**decodeBase64Messages** | **Boolean** | Decode message text from base64 before storing. Enable if your queue messages are base64-encoded. |  [optional] |
|**queueName** | **String** | Queue name to consume from. |  [optional] |
|**visibilityTimeoutSeconds** | **Integer** | How long (in seconds) a dequeued message stays invisible before reappearing. Min: 1, Max: 43200. |  [optional] |
|**logType** | [**LogTypeEnum**](#LogTypeEnum) | Which Redshift audit log to ingest. Must be one of the supported log types (connectionlog, userlog). |  |
|**certificateId** | **String** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. |  |
|**recordTypeIds** | **List&lt;String&gt;** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. |  |
|**eventStates** | **List&lt;String&gt;** | State of events, can be multiple |  [optional] |
|**cvssV3Severity** | **NistCVSSV3Severity** |  |  [optional] |
|**noRejected** | **Boolean** | When true, exclude CVEs that are in the Rejected state. |  [optional] |
|**endpoint** | **String** | Endpoint URL for the object storage service (e.g., https://minio.example.com, https://s3.amazonaws.com) |  |
|**skipSslVerification** | **Boolean** | SkipSSLVerification disables TLS certificate verification. Enable when connecting to Splunk instances using self-signed certificates. |  [optional] |
|**usePathStyle** | **Boolean** | Whether to use path-style URLs (bucket.endpoint.com/object vs endpoint.com/bucket/object). Most S3-compatible services require this to be true. |  [optional] |
|**orgUrl** | **String** | The URL of the Okta organization |  [optional] |
|**subdomain** | **String** | Portal subdomain, e.g. \&quot;acme\&quot; for acme.tessian-app.com. |  |
|**model** | **String** | Filter completions by model (e.g. gpt-4o). Leave empty to fetch all models. |  [optional] |
|**confidence** | **Integer** | Minimum confidence score for indicators (0-100). Defaults to 50. |  [optional] |
|**filterMode** | **String** | Logical operator for combining filters: \&quot;and\&quot; or \&quot;or\&quot;. Defaults to \&quot;and\&quot;. |  [optional] |
|**patternType** | **String** | STIX pattern type filter (e.g. \&quot;stix\&quot;). Defaults to \&quot;stix\&quot;. |  [optional] |
|**categoryType** | **String** | The category of logs to pull |  [optional] |
|**compartmentOcid** | **String** | OCID of the compartment whose logs are searched. The root compartment&#39;s OCID is the tenancy OCID. |  |
|**fingerprint** | **String** | Fingerprint of the uploaded API signing key. |  |
|**privateKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**privateKeyPassphrase** | [**ModelsSecret**](ModelsSecret.md) |  |  [optional] |
|**tenancyOcid** | **String** | OCID of the tenancy the API signing key belongs to. |  |
|**userOcid** | **String** | OCID of the API user the signing key is registered against. |  |
|**logGroupOcid** | **String** | OCID of one log group in the compartment to narrow the search to. Empty searches every log group in the compartment. |  [optional] |
|**logOcid** | **String** | OCID of one log in the log group to narrow the search to. Needs the log group it belongs to. |  [optional] |
|**queryFilter** | **String** | Optional Logging query &#x60;where&#x60; clause, e.g. &#x60;type &#x3D; &#39;com.oraclecloud.vcn.flowlogs.DataEvent&#39;&#x60;. |  [optional] |
|**githubAppInstallationId** | **String** | GitHub App Installation ID (required when using GitHub App authentication) |  [optional] |
|**githubClientId** | **String** | GitHub Client ID (alternative to personal access token) |  [optional] |
|**url** | **String** | Base URL for the Prisma Cloud API (e.g., https://api.prismacloud.io) |  |
|**webhookTypes** | **List&lt;String&gt;** | WebhookTypes restricts which webhook_type values are emitted. Empty &#x3D; keep all. |  [optional] |
|**apiToken** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**providerAlias** | **String** | Alias of the Prowler provider to trigger a scan for. This is the alias you set when adding the provider in the Prowler UI. |  |
|**providerType** | **List&lt;String&gt;** | Filter findings by cloud provider type. Valid values: alibabacloud, aws, azure, cloudflare, gcp, github, googleworkspace, iac, image, kubernetes, m365, mongodbatlas, openstack, oraclecloud. |  [optional] |
|**domainUrl** | **String** | Domain URL for the Salesforce instance |  [optional] |
|**insecureSkipVerify** | **Boolean** | Allow connections to consoles with self-signed or private-CA TLS certificates. |  [optional] |
|**dbInstanceIdentifier** | **String** | Identifier of a specific RDS DB instance to scope ingestion. |  |
|**evaluationContextIdentifier** | **String** | Filters proactive resource evaluations for a given infrastructure deployment. |  [optional] |
|**authentication** | [**SailpointEventsAuthConfig**](SailpointEventsAuthConfig.md) |  |  |
|**searchDelayMinutes** | **Integer** | How far below now (in minutes) to cap the query window, to guard against SailPoint Search-index lag. Defaults to 60. |  [optional] |
|**includeInactive** | **Boolean** | Include inactive users in the results |  [optional] |
|**includePlannedDeletion** | **Boolean** | Whether or not to include secrets scheduled for deletion |  [optional] |
|**hostName** | **String** | For self-hosted, specify your host name here. Otherwise, leave it default as sentry.io. |  |
|**instanceName** | **String** | Name of the ServiceNow instance |  |
|**teamId** | **String** | Filter by the given team. |  [optional] |
|**account** | **String** | The unique identifier for your Snowflake account, typically in the form of &#39;organization-account_name&#39;. |  |
|**role** | **String** | The name of the Role your service account was granted which can access the target data. |  |
|**warehouse** | **String** | The Snowflake virtual warehouse used to execute queries. A warehouse is required because queries run on compute. |  |
|**database** | **String** | The name of the Snowflake database to connect to and perform operations on |  |
|**port** | **Integer** | REST API port (default 8089) |  [optional] |
|**savedSearchNames** | **List&lt;String&gt;** | Names of saved searches to ingest results for. |  [optional] |
|**realm** | **String** | Realm is the Splunk Observability Cloud realm (e.g., us0, us1, eu0). |  [optional] |
|**preSharedKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**rate** | **Integer** | The rate at which to generate records (between 1 and 1000) per second |  [optional] |
|**customTemplate** | **String** | A custom template using the functions we provide to generate demo data |  [optional] |
|**certFingerprints** | [**List&lt;SyslogCertFingerprint&gt;**](SyslogCertFingerprint.md) | CertFingerprints is an optional list of client cert SHA-256 fingerprints used to identify which pipeline an incoming syslog connection belongs to. |  [optional] |
|**tailnetId** | **String** | Your Tailnet ID. Leave blank to use the default tailnet of the OAuth credential. |  |
|**userRoleOption** | **TailscaleUserRole** |  |  [optional] |
|**userTypeOption** | **TailscaleUserType** |  |  [optional] |
|**states** | **Set&lt;String&gt;** | Vulnerability states to fetch. Defaults to OPEN and REOPENED, matching Tenable&#39;s own default. Include FIXED to also receive remediation records. |  [optional] |
|**operationNames** | **List&lt;String&gt;** | Filter by specific operation names (optional) |  [optional] |
|**tenantDomain** | **String** | The Tines tenant domain (e.g., your-org.tines.com) |  |
|**userIds** | **List&lt;String&gt;** | Filter by specific user IDs (optional) |  [optional] |
|**storyId** | **String** | Filter by the given story. |  [optional] |
|**tenantUrl** | **String** | Unique URL for your Tines instance |  |
|**actorSid** | **String** | Only includes events initiated by this Actor. Useful for auditing actions taken by specific users or API credentials. |  [optional] |
|**replicationStartTime** | **String** | Only include events after this time for the initial sync. If not specified, returns all events from the start. Must be a valid ISO 8601 formatted datetime string: yyyy-MM-dd&#39;T&#39;HH:mm:ss&#39;Z&#39; |  [optional] |
|**resourceSid** | **String** | Only include events that refer to this resource. Useful for discovering the history of a specific resource. |  [optional] |
|**streams** | **List&lt;String&gt;** | ServiceNow streams to fetch data from |  [optional] |
|**severityFilter** | **List&lt;String&gt;** | Optional filter: restrict returned findings to the specified CVSS severity levels. |  [optional] |
|**statusFilter** | **List&lt;String&gt;** | Optional filter: restrict returned detections to the specified statuses. |  [optional] |
|**cloudProvider** | **String** | Cloud provider to scope the asset search to. Upwind requires at least one condition in the search body; we use cloud_provider as that mandatory filter. |  |
|**enrichDetails** | **Boolean** | Fetch each detection&#39;s detail record and add it under detail_record. |  [optional] |
|**withPayload** | **Boolean** | Whether to include detailed payload information in the events. |  [optional] |
|**customerId** | **String** | Optional: Filter audit logs by specific customer ID |  [optional] |
|**assetStatus** | **List&lt;WizAssetStatus&gt;** | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. |  [optional] |
|**detectionMethod** | **List&lt;WizDetectionMethod&gt;** | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. |  [optional] |
|**vendorSeverity** | **List&lt;WizVendorSeverity&gt;** | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; |  [optional] |
|**accountInfo** | **String** | Account Info - Colon separated strings containing Bank ID and Account Number |  |
|**gatewayEntityId** | **String** | Entity ID provided by Wells Fargo during initial company setup |  [optional] |
|**subDomain** | **String** | This is the subdomain found in your Zendesk account URL For example, if the URL is https://demo.zendesk.com then the subdomain will be demo |  |



## Enum: LogCategoryEnum

| Name | Value |
|---- | -----|
| KUBE_AUDIT_ADMIN | &quot;kube-audit-admin&quot; |
| KUBE_AUDIT | &quot;kube-audit&quot; |



## Enum: SeverityEnum

| Name | Value |
|---- | -----|
| CRITICAL | &quot;CRITICAL&quot; |
| HIGH | &quot;HIGH&quot; |
| MEDIUM | &quot;MEDIUM&quot; |
| LOW | &quot;LOW&quot; |



## Enum: CompressionEnum

| Name | Value |
|---- | -----|
| AUTO | &quot;auto&quot; |
| GZIP | &quot;gzip&quot; |
| NONE | &quot;none&quot; |



## Enum: FormatEnum

| Name | Value |
|---- | -----|
| JSON | &quot;json&quot; |
| JSONL | &quot;jsonl&quot; |
| WSV | &quot;wsv&quot; |



## Enum: PartitionFormatEnum

| Name | Value |
|---- | -----|
| FLAT_HIVE_COMPLIANT | &quot;flat hive compliant&quot; |
| HIVE_COMPLIANT | &quot;hive compliant&quot; |
| SIMPLE_DATE | &quot;simple date&quot; |



## Enum: AlertStatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| CLEARED | &quot;cleared&quot; |



## Enum: EnvironmentEnum

| Name | Value |
|---- | -----|
| PRODUCTION | &quot;production&quot; |
| SANDBOX | &quot;sandbox&quot; |
| DEVELOPMENT | &quot;development&quot; |



## Enum: SiteEnum

| Name | Value |
|---- | -----|
| DATADOGHQ_COM | &quot;datadoghq.com&quot; |
| US3_DATADOGHQ_COM | &quot;us3.datadoghq.com&quot; |
| US5_DATADOGHQ_COM | &quot;us5.datadoghq.com&quot; |
| DATADOGHQ_EU | &quot;datadoghq.eu&quot; |
| AP1_DATADOGHQ_COM | &quot;ap1.datadoghq.com&quot; |
| AP2_DATADOGHQ_COM | &quot;ap2.datadoghq.com&quot; |
| DDOG_GOV_COM | &quot;ddog-gov.com&quot; |



## Enum: CategoryEnum

| Name | Value |
|---- | -----|
| AUDIT_LOGS | &quot;AuditLogs&quot; |
| SIGNIN_LOGS | &quot;SigninLogs&quot; |
| AAD_NON_INTERACTIVE_USER_SIGN_IN_LOGS | &quot;AADNonInteractiveUserSignInLogs&quot; |
| AAD_SERVICE_PRINCIPAL_SIGN_IN_LOGS | &quot;AADServicePrincipalSignInLogs&quot; |
| AAD_MANAGED_IDENTITY_SIGN_IN_LOGS | &quot;AADManagedIdentitySignInLogs&quot; |



## Enum: AccountTypeEnum

| Name | Value |
|---- | -----|
| ALL | &quot;all&quot; |
| ACH | &quot;ach&quot; |
| LIABILITY | &quot;liability&quot; |



## Enum: ResourceTypeEnum

| Name | Value |
|---- | -----|
| ALL | &quot;all&quot; |
| PAYMENT | &quot;payment&quot; |
| ENTITY | &quot;entity&quot; |
| ACCOUNT | &quot;account&quot; |
| CREDIT_SCORE | &quot;credit_score&quot; |



## Enum: LogTypeEnum

| Name | Value |
|---- | -----|
| CONNECTIONLOG | &quot;connectionlog&quot; |
| USERLOG | &quot;userlog&quot; |



