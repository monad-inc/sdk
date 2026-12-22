# SecretProcessesorInputConfigSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backfill_start_time** | **str** | Date to start fetching data from. If not specified, Data is fetched since one year ago. All syncs thereafter will be of incremental data. | [optional] 
**client_id** | [**ModelsSecret**](ModelsSecret.md) |  | 
**client_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**cluster_resource_id** | **str** |  | [optional] 
**log_category** | **str** |  | 
**source** | [**AksAuditLogsSourceConfig**](AksAuditLogsSourceConfig.md) |  | [optional] 
**tenant_id** | **str** | The tenant ID of the Azure AD application | 
**use_synthetic_data** | **bool** | Generate synthetic demo data instead of connecting to the real data source. | [optional] 
**correlation_id** | **str** | The correlation ID of the log | [optional] 
**rate_limit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  | [optional] 
**resource_group_name** | **str** | The name of the resource group containing the virtual network | [optional] 
**resource_provider** | **str** | The provider of the resource | [optional] 
**resource_uri** | **str** | The URI of the resource | [optional] 
**subscription_id** | **str** | The Azure subscription ID where the virtual network and storage account are located | [optional] 
**account_url** | **str** | Represents your storage account in Azure. Typically of the format https://{account}.blob.core.windows.net. | [optional] 
**compression** | **str** | The compression format of objects in the Azure container | [optional] 
**container** | **str** | A container organizes a set of blobs, similar to a directory in a file system. | [optional] 
**format** | **str** | File format of the Blob storage objects in Azure. | [optional] 
**partition_format** | **str** | Partition format of your Azure container. Options: hive compliant (&#39;year&#x3D;2024/month&#x3D;01/day&#x3D;01&#39;), flat hive compliant (&#39;dt&#x3D;2024-01-01&#39;), simple date (&#39;2024/01/01&#39;), or custom (specify your own template in PartitionFormatTemplate). | [optional] 
**partition_format_template** | **str** | Only used when PartitionFormat is \&quot;custom\&quot;: the template describing your bucket&#39;s partition path, e.g. &#39;y&#x3D;{yyyy}/m&#x3D;{mm}/d&#x3D;{dd}&#39;. | [optional] 
**prefix** | **str** | An optional prefix for Azure object keys to organize data within the container | [optional] 
**record_location** | **str** | Location of the record in the object. Applies only for JSON objects. Leave empty for the entire record. | [optional] 
**region** | **str** | The Azure region where the virtual network is located | [optional] 
**storage_account_url** | **str** | The Azure storage account URL where flow logs are stored | [optional] 
**virtual_network_name** | **str** | The name of the virtual network for which flow logs are being collected | [optional] 
**auth_config** | [**GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig**](GithubComMonadIncInputsPkgInputsGithubCommonAuthConfig.md) |  | [optional] 
**scope** | [**GithubActionsWorkflowLogsWebhookScopeConfig**](GithubActionsWorkflowLogsWebhookScopeConfig.md) |  | [optional] 
**webhook_secret** | [**ModelsSecret**](ModelsSecret.md) |  | 
**auth_type** | **str** | Authentication type (service_account or oauth) | [optional] 
**email** | **str** | Email address to use for authenticating with Google Cloud (required for service_account auth). | [optional] 
**ingestion_delay** | **int** | The ingestion delay in seconds for the data source | [optional] 
**query** | **str** | The query to run against the Log Analytics workspace | 
**workspace_id** | **str** | The workspace ID of the Log Analytics workspace | 
**log_type** | **str** |  | [optional] 
**rate** | **int** | The rate at which to generate records (between 1 and 1000) per second | [optional] 
**record_type** | **str** | The type of record to generate | [optional] 
**custom_template** | **str** | A custom template using the functions we provide to generate demo data | [optional] 
**story_id** | **str** | Filter by the given story. | [optional] 
**team_id** | **str** | Filter by the given team. | [optional] 
**tenant_url** | **str** | Unique URL for your Tines instance | 
**asset_status** | [**List[WizAssetStatus]**](WizAssetStatus.md) | Asset status types for Wiz. Ex: &#39;ACTIVE&#39;, &#39;INACTIVE&#39;. | [optional] 
**asset_types** | [**List[WizAssetType]**](WizAssetType.md) | Asset types for Wiz. Ex: &#39;VIRTUAL_MACHINE&#39;, &#39;CONTAINER&#39;, etc. | 
**detection_method** | [**List[WizDetectionMethod]**](WizDetectionMethod.md) | Detection method types for Wiz. Ex: &#39;AGENT&#39;, &#39;CLOUD&#39;, &#39;AGENT_CLOUD&#39;. | [optional] 
**endpoint_url** | **str** | Endpoint URL for the Wiz API. Ex: &#39;https://api.wiz.io/v1/vulnerability-findings&#39;. | 
**status** | [**List[WizStatus]**](WizStatus.md) | Status types for Wiz. Ex: &#39;OPEN&#39;, &#39;RESOLVED&#39;. | [optional] 
**vendor_severity** | [**List[WizVendorSeverity]**](WizVendorSeverity.md) | Vendor severity types for Wiz. Ex: &#39;CRITICAL&#39;, &#39;HIGH&#39;, &#39;MEDIUM&#39;, &#39;LOW&#39; | [optional] 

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


