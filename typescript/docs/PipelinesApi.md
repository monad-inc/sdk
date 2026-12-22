# .PipelinesApi

All URIs are relative to *https://monad.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createPipeline**](PipelinesApi.md#createPipeline) | **POST** /v2/{organization_id}/pipelines | Create pipeline
[**deletePipeline**](PipelinesApi.md#deletePipeline) | **DELETE** /v2/{organization_id}/pipelines/{pipeline_id} | Delete pipeline
[**deletePipelineV1**](PipelinesApi.md#deletePipelineV1) | **DELETE** /v1/{organization_id}/pipelines/{pipeline_id} | Delete pipeline
[**forceGraduateSchemaState**](PipelinesApi.md#forceGraduateSchemaState) | **POST** /v2/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id}/schema/graduate | Force graduate schema state
[**getMetricsForPipelines**](PipelinesApi.md#getMetricsForPipelines) | **GET** /v2/{organization_id}/pipelines/metrics | Get metrics for specific pipelines
[**getNodeRetryQueue**](PipelinesApi.md#getNodeRetryQueue) | **GET** /v1/{organization_id}/data/retry/{pipeline_id}/{node_id} | Get node retry queue
[**getOrganizationSummary**](PipelinesApi.md#getOrganizationSummary) | **GET** /v2/{organization_id}/pipeline_summary | Get status of all pipelines for an organization
[**getPipeline**](PipelinesApi.md#getPipeline) | **GET** /v1/{organization_id}/pipelines/{pipeline_id} | Get pipeline
[**getPipelineConfig**](PipelinesApi.md#getPipelineConfig) | **GET** /v2/{organization_id}/pipelines/{pipeline_id} | Get pipeline configuration
[**getPipelineEdgeConditionOperatorTypes**](PipelinesApi.md#getPipelineEdgeConditionOperatorTypes) | **GET** /v3/pipeline_edges/edge_condition_operator_types | Conditional types for edge conditions
[**getPipelineEdgeConditionRules**](PipelinesApi.md#getPipelineEdgeConditionRules) | **GET** /v3/pipeline_edges/edge_condition_rules | Rules for edge conditions
[**getPipelineMetrics**](PipelinesApi.md#getPipelineMetrics) | **GET** /v2/{organization_id}/metrics/pipelines/{pipeline_id} | Get pipeline metrics
[**getPipelineNodeMetrics**](PipelinesApi.md#getPipelineNodeMetrics) | **GET** /v2/{organization_id}/metrics/pipelines/{pipeline_id}/{node_id} | Get pipeline node metrics
[**getPipelineNodeMetricsV2**](PipelinesApi.md#getPipelineNodeMetricsV2) | **GET** /v2/{organization_id}/pipelines/{pipeline_id}/{node_id}/metrics | Get pipeline node metrics
[**getPipelineNodeStatus**](PipelinesApi.md#getPipelineNodeStatus) | **GET** /v2/{organization_id}/pipelines/{pipeline_id}/status/{node_id} | Get pipeline node status
[**getPipelineStatus**](PipelinesApi.md#getPipelineStatus) | **GET** /v2/{organization_id}/pipelines/{pipeline_id}/status | Get pipeline status
[**getPipelinesStatuses**](PipelinesApi.md#getPipelinesStatuses) | **GET** /v2/{organization_id}/pipelines/statuses | Get pipeline status
[**getSchemaState**](PipelinesApi.md#getSchemaState) | **GET** /v3/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id}/schema-detection | Get schema state
[**listPipelines**](PipelinesApi.md#listPipelines) | **GET** /v2/{organization_id}/pipelines | List pipelines
[**listPipelinesV1**](PipelinesApi.md#listPipelinesV1) | **GET** /v1/{organization_id}/pipelines | List pipelines
[**listSchemaHistory**](PipelinesApi.md#listSchemaHistory) | **GET** /v3/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id}/schema-detection/events | List schema history
[**purgeEdgeDeadLetters**](PipelinesApi.md#purgeEdgeDeadLetters) | **POST** /v3/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id}/dead-letters/purge | Purge edge dead letters
[**purgePipeline**](PipelinesApi.md#purgePipeline) | **POST** /v3/{organization_id}/pipelines/{pipeline_id}/purge | Purge pipeline data
[**purgePipelineDeadLetters**](PipelinesApi.md#purgePipelineDeadLetters) | **POST** /v3/{organization_id}/pipelines/{pipeline_id}/dead-letters/purge | Purge pipeline dead letters
[**purgePipelineNode**](PipelinesApi.md#purgePipelineNode) | **POST** /v3/{organization_id}/pipelines/{pipeline_id}/nodes/{node_id}/purge | Purge pipeline node data
[**resetSchemaState**](PipelinesApi.md#resetSchemaState) | **POST** /v2/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id}/schema/reset | Reset schema state
[**streamDeadLetters**](PipelinesApi.md#streamDeadLetters) | **GET** /v1/{organization_id}/data/dead-letters/{pipeline_id}/{edge_id} | Stream edge dead letters
[**testPipelineNodeConnection**](PipelinesApi.md#testPipelineNodeConnection) | **POST** /v2/{organization_id}/pipelines/{pipeline_id}/test-connection | Test a pipeline node connection
[**triggerPipeline**](PipelinesApi.md#triggerPipeline) | **POST** /v2/{organization_id}/pipelines/{pipeline_id}/trigger | Trigger pipeline manually
[**updatePipeline**](PipelinesApi.md#updatePipeline) | **PATCH** /v2/{organization_id}/pipelines/{pipeline_id} | Update pipeline
[**updatePipelineEdge**](PipelinesApi.md#updatePipelineEdge) | **PATCH** /v2/{organization_id}/pipelines/{pipeline_id}/edges/{edge_id} | Update pipeline edge
[**updatePipelineV1**](PipelinesApi.md#updatePipelineV1) | **PATCH** /v1/{organization_id}/pipelines/{pipeline_id} | Update pipeline


# **createPipeline**
> ModelsPipelineConfigV2 createPipeline(createPipelineRequest)

Create a new pipeline with specified configuration

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiCreatePipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiCreatePipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Request body for creating a pipeline
  createPipelineRequest: null,
};

const data = await apiInstance.createPipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPipelineRequest** | **CreatePipelineRequest**| Request body for creating a pipeline |
 **organizationId** | [**string**] | Organization ID | defaults to undefined


### Return type

**ModelsPipelineConfigV2**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Pipeline created successfully |  -  |
**400** | Invalid JSON request body or Failed to create pipeline |  -  |
**403** | Node config overrides or failure_settings are not enabled for this organization |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **deletePipeline**
> string deletePipeline()

Delete pipeline

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiDeletePipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiDeletePipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.deletePipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline deleted successfully |  -  |
**500** | Failed to delete pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **deletePipelineV1**
> string deletePipelineV1()

Delete pipeline

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiDeletePipelineV1Request } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiDeletePipelineV1Request = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.deletePipelineV1(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline deleted successfully |  -  |
**500** | Failed to delete pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **forceGraduateSchemaState**
> void forceGraduateSchemaState()

Force an edge in learning mode to immediately graduate to detection mode

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiForceGraduateSchemaStateRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiForceGraduateSchemaStateRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.forceGraduateSchemaState(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**void**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Schema state graduated to detection mode |  -  |
**400** | Edge is not in learning mode |  -  |
**500** | Internal server error |  -  |
**504** | Pipeline is not currently running |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getMetricsForPipelines**
> RoutesV2MetricsResponse getMetricsForPipelines()

Get aggregated ingress and egress metrics for specific pipelines

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetMetricsForPipelinesRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetMetricsForPipelinesRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Comma-separated list of pipeline IDs
  pipelineIds: "pipeline_ids_example",
    // Resolution for metrics (default: 5m) (optional)
  resolution: "resolution_example",
};

const data = await apiInstance.getMetricsForPipelines(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineIds** | [**string**] | Comma-separated list of pipeline IDs | defaults to undefined
 **resolution** | [**string**] | Resolution for metrics (default: 5m) | (optional) defaults to undefined


### Return type

**RoutesV2MetricsResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline metrics data |  -  |
**400** | Bad request error |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getNodeRetryQueue**
> Array<RoutesRetryQueueMessage> getNodeRetryQueue()

Return records currently queued for retry on a pipeline node

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetNodeRetryQueueRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetNodeRetryQueueRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node ID
  nodeId: "node_id_example",
    // Max records to return (1-10, default 10) (optional)
  limit: 1,
    // Omit record payloads — a cheap presence check (optional)
  metaOnly: true,
};

const data = await apiInstance.getNodeRetryQueue(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **nodeId** | [**string**] | Node ID | defaults to undefined
 **limit** | [**number**] | Max records to return (1-10, default 10) | (optional) defaults to undefined
 **metaOnly** | [**boolean**] | Omit record payloads — a cheap presence check | (optional) defaults to undefined


### Return type

**Array<RoutesRetryQueueMessage>**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Records queued for retry |  -  |
**500** | Failed to read retry queue |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getOrganizationSummary**
> RoutesV2GetOrganizationSummaryResponse getOrganizationSummary()

Get status of all pipelines for an organization

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetOrganizationSummaryRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetOrganizationSummaryRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // ISO3339 start time, default 24 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
};

const data = await apiInstance.getOrganizationSummary(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 24 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined


### Return type

**RoutesV2GetOrganizationSummaryResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Organization Pipeline Summary |  -  |
**500** | Failed to get pipelines for organization |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipeline**
> ModelsPipeline getPipeline()

Get pipeline

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.getPipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**ModelsPipeline**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline details |  -  |
**500** | Failed to get pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineConfig**
> ModelsPipelineConfigV2 getPipelineConfig()

Retrieve a specific pipeline configuration by pipeline ID

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineConfigRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineConfigRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Include the status of the pipeline nodes (optional)
  includeStatus: true,
};

const data = await apiInstance.getPipelineConfig(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **includeStatus** | [**boolean**] | Include the status of the pipeline nodes | (optional) defaults to undefined


### Return type

**ModelsPipelineConfigV2**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline configuration retrieved successfully |  -  |
**500** | Failed to get pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineEdgeConditionOperatorTypes**
> string getPipelineEdgeConditionOperatorTypes()

Returns the conditional types for edge conditions

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request = {};

const data = await apiInstance.getPipelineEdgeConditionOperatorTypes(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters
This endpoint does not need any parameter.


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Conditions returned succesfully |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineEdgeConditionRules**
> string getPipelineEdgeConditionRules()

Returns the rules for edge conditions

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request = {};

const data = await apiInstance.getPipelineEdgeConditionRules(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters
This endpoint does not need any parameter.


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Rules returned succesfully |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineMetrics**
> ModelsPipelineMetrics getPipelineMetrics()

Get time series metrics for a pipeline

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineMetricsRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineMetricsRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors)
  metric: "metric_example",
    // ISO3339 start time, default 6 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
    // Resolution of the data, default determined by time window (optional)
  resolution: "resolution_example",
};

const data = await apiInstance.getPipelineMetrics(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **metric** | [**string**] | Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors) | defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 6 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined
 **resolution** | [**string**] | Resolution of the data, default determined by time window | (optional) defaults to undefined


### Return type

**ModelsPipelineMetrics**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline metrics |  -  |
**400** | Bad request |  -  |
**404** | Pipeline not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineNodeMetrics**
> ModelsPipelineMetrics getPipelineNodeMetrics()

Get pipeline node metrics

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineNodeMetricsRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineNodeMetricsRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node ID
  nodeId: "node_id_example",
    // Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors)
  metric: "metric_example",
    // ISO3339 start time, default 6 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
    // Resolution of the data, default determined by time window (optional)
  resolution: "resolution_example",
};

const data = await apiInstance.getPipelineNodeMetrics(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **nodeId** | [**string**] | Node ID | defaults to undefined
 **metric** | [**string**] | Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors) | defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 6 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined
 **resolution** | [**string**] | Resolution of the data, default determined by time window | (optional) defaults to undefined


### Return type

**ModelsPipelineMetrics**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline node metrics |  -  |
**400** | Bad request |  -  |
**404** | Pipeline or node not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineNodeMetricsV2**
> ModelsPipelineMetrics getPipelineNodeMetricsV2()

Get pipeline node metrics

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineNodeMetricsV2Request } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineNodeMetricsV2Request = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node ID
  nodeId: "node_id_example",
    // Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors)
  metric: "metric_example",
    // ISO3339 start time, default 6 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
    // Resolution of the data, default determined by time window (optional)
  resolution: "resolution_example",
};

const data = await apiInstance.getPipelineNodeMetricsV2(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **nodeId** | [**string**] | Node ID | defaults to undefined
 **metric** | [**string**] | Metric to retrieve (ingress_bytes|egress_bytes|ingress_records|egress_records|errors) | defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 6 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined
 **resolution** | [**string**] | Resolution of the data, default determined by time window | (optional) defaults to undefined


### Return type

**ModelsPipelineMetrics**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline node metrics |  -  |
**400** | Bad request |  -  |
**404** | Pipeline or node not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineNodeStatus**
> RoutesV2PipelineNodeStatusResponse getPipelineNodeStatus()

Get pipeline node status

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineNodeStatusRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineNodeStatusRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node ID
  nodeId: "node_id_example",
    // Metrics to retrieve (all|health|ingress_bytes|egress_bytes|ingress_records|egress_records|backpressure) (optional)
  metrics: [
    "metrics_example",
  ],
    // ISO3339 start time, default 24 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
};

const data = await apiInstance.getPipelineNodeStatus(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **nodeId** | [**string**] | Node ID | defaults to undefined
 **metrics** | **Array&lt;string&gt;** | Metrics to retrieve (all|health|ingress_bytes|egress_bytes|ingress_records|egress_records|backpressure) | (optional) defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 24 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined


### Return type

**RoutesV2PipelineNodeStatusResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline Node status |  -  |
**500** | Failed to get pipeline node status |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelineStatus**
> PipelinesStatus getPipelineStatus()

Get pipeline status

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelineStatusRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelineStatusRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Metrics to retrieve (all|health|ingress_bytes|egress_bytes|ingress_records|egress_records|backpressure|edges) (optional)
  metrics: [
    "metrics_example",
  ],
    // ISO3339 start time, default 24 hours ago (optional)
  start: "start_example",
    // ISO3339 end time, default now (optional)
  end: "end_example",
};

const data = await apiInstance.getPipelineStatus(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **metrics** | **Array&lt;string&gt;** | Metrics to retrieve (all|health|ingress_bytes|egress_bytes|ingress_records|egress_records|backpressure|edges) | (optional) defaults to undefined
 **start** | [**string**] | ISO3339 start time, default 24 hours ago | (optional) defaults to undefined
 **end** | [**string**] | ISO3339 end time, default now | (optional) defaults to undefined


### Return type

**PipelinesStatus**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline status |  -  |
**500** | Failed to get pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getPipelinesStatuses**
> Array<RoutesV2PipelineWithStatus> getPipelinesStatuses()

Retrieve the status of pipelines within an organization for a specified time period.

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetPipelinesStatusesRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetPipelinesStatusesRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Batch size for reading pipelines (default 10, max 500); the response includes every pipeline from offset on (optional)
  limit: 1,
    // Number of pipelines to skip (default 0) (optional)
  offset: 1,
    // Start time (RFC3339 format) for status metrics (default: 24 hours ago) (optional)
  start: "start_example",
    // End time (RFC3339 format) for status metrics (default: now) (optional)
  end: "end_example",
};

const data = await apiInstance.getPipelinesStatuses(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **limit** | [**number**] | Batch size for reading pipelines (default 10, max 500); the response includes every pipeline from offset on | (optional) defaults to undefined
 **offset** | [**number**] | Number of pipelines to skip (default 0) | (optional) defaults to undefined
 **start** | [**string**] | Start time (RFC3339 format) for status metrics (default: 24 hours ago) | (optional) defaults to undefined
 **end** | [**string**] | End time (RFC3339 format) for status metrics (default: now) | (optional) defaults to undefined


### Return type

**Array<RoutesV2PipelineWithStatus>**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of pipelines with status |  -  |
**400** | Invalid query parameters or time range |  -  |
**500** | Failed to retrieve pipeline status |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **getSchemaState**
> RoutesV3SchemaStateResponse getSchemaState()

Get the current schema state for a pipeline edge

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiGetSchemaStateRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiGetSchemaStateRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.getSchemaState(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**RoutesV3SchemaStateResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Current schema state |  -  |
**404** | Schema state not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **listPipelines**
> ModelsPipelineList listPipelines()

List pipelines

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiListPipelinesRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiListPipelinesRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Page size (default 10, max 500) (optional)
  limit: 1,
    // Offset (optional)
  offset: 1,
    // Include the status of the pipeline nodes (optional)
  includeStatus: true,
};

const data = await apiInstance.listPipelines(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **limit** | [**number**] | Page size (default 10, max 500) | (optional) defaults to undefined
 **offset** | [**number**] | Offset | (optional) defaults to undefined
 **includeStatus** | [**boolean**] | Include the status of the pipeline nodes | (optional) defaults to undefined


### Return type

**ModelsPipelineList**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of pipelines |  -  |
**400** | Invalid limit or offset |  -  |
**500** | Failed to list pipelines |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **listPipelinesV1**
> ModelsPipelineList listPipelinesV1()

List pipelines

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiListPipelinesV1Request } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiListPipelinesV1Request = {
    // Organization ID
  organizationId: "organization_id_example",
    // Page size (default 10, max 500) (optional)
  limit: 1,
    // Offset (optional)
  offset: 1,
};

const data = await apiInstance.listPipelinesV1(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **limit** | [**number**] | Page size (default 10, max 500) | (optional) defaults to undefined
 **offset** | [**number**] | Offset | (optional) defaults to undefined


### Return type

**ModelsPipelineList**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of pipelines |  -  |
**400** | Invalid limit or offset |  -  |
**500** | Failed to list pipelines |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **listSchemaHistory**
> Array<RoutesV3SchemaHistoryEntryResponse> listSchemaHistory()

List schema drift events for a pipeline edge

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiListSchemaHistoryRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiListSchemaHistoryRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.listSchemaHistory(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**Array<RoutesV3SchemaHistoryEntryResponse>**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Schema history |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **purgeEdgeDeadLetters**
> ModelsPipelinePurgeResponse purgeEdgeDeadLetters()

Purge the dead letters held on a pipeline edge. Live, retry and backoff data is kept. Requires the dead_letters feature.

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiPurgeEdgeDeadLettersRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiPurgeEdgeDeadLettersRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.purgeEdgeDeadLetters(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**ModelsPipelinePurgeResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purge completed |  -  |
**403** | Insufficient permissions or feature not enabled |  -  |
**404** | Pipeline or edge not found |  -  |
**500** | Operator returned an error or NATS transport failed |  -  |
**504** | No leaf operator answered in time |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **purgePipeline**
> ModelsPipelinePurgeResponse purgePipeline()

Purge all messages from a pipeline\'s NATS stream

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiPurgePipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiPurgePipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.purgePipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**ModelsPipelinePurgeResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purge completed |  -  |
**403** | Insufficient permissions |  -  |
**404** | Pipeline not found |  -  |
**500** | Operator returned an error or NATS transport failed |  -  |
**504** | No leaf operator answered (pipeline not scheduled) |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **purgePipelineDeadLetters**
> ModelsPipelinePurgeResponse purgePipelineDeadLetters()

Purge the dead letters held on every edge of a pipeline. Live, retry and backoff data is kept. Requires the dead_letters feature.

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiPurgePipelineDeadLettersRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiPurgePipelineDeadLettersRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.purgePipelineDeadLetters(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**ModelsPipelinePurgeResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purge completed |  -  |
**403** | Insufficient permissions or feature not enabled |  -  |
**404** | Pipeline not found |  -  |
**500** | Operator returned an error or NATS transport failed |  -  |
**504** | No leaf operator answered in time |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **purgePipelineNode**
> ModelsPipelinePurgeResponse purgePipelineNode()

Purge messages destined for a specific pipeline node

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiPurgePipelineNodeRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiPurgePipelineNodeRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node ID
  nodeId: "node_id_example",
};

const data = await apiInstance.purgePipelineNode(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **nodeId** | [**string**] | Node ID | defaults to undefined


### Return type

**ModelsPipelinePurgeResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Purge completed |  -  |
**403** | Insufficient permissions |  -  |
**404** | Pipeline not found |  -  |
**500** | Operator returned an error or NATS transport failed |  -  |
**504** | No leaf operator answered (pipeline not scheduled) |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **resetSchemaState**
> void resetSchemaState()

Delete the current schema state for an edge and signal the sidecar to restart in learning mode

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiResetSchemaStateRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiResetSchemaStateRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.resetSchemaState(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**void**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Schema state reset successfully |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **streamDeadLetters**
> string streamDeadLetters()

Stream a sample of the records dead-lettered on a pipeline edge, each with its error. A dead letter over 1 MiB has at most the first 1 MiB of its record, as text, and record_truncated says whether that cut it. Requires the dead_letters feature.

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiStreamDeadLettersRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiStreamDeadLettersRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
};

const data = await apiInstance.streamDeadLetters(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/event-stream


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Dead letter stream |  -  |
**403** | Insufficient permissions or feature not enabled |  -  |
**404** | Pipeline or edge not found |  -  |
**500** | Failed to create consumer |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **testPipelineNodeConnection**
> RoutesV2SuccessResponse testPipelineNodeConnection(testPipelineNodeConnectionRequest)

Tests the connection for a node\'s submitted config (effective config plus one-shot ephemeral values). Nothing is persisted.

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiTestPipelineNodeConnectionRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiTestPipelineNodeConnectionRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Node config to test
  testPipelineNodeConnectionRequest: null,
};

const data = await apiInstance.testPipelineNodeConnection(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **testPipelineNodeConnectionRequest** | **TestPipelineNodeConnectionRequest**| Node config to test |
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**RoutesV2SuccessResponse**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Connection test successful |  -  |
**400** | Invalid request body or unsupported component type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **triggerPipeline**
> string triggerPipeline()

Manually trigger a cron-scheduled pipeline to run

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiTriggerPipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiTriggerPipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
};

const data = await apiInstance.triggerPipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**string**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline triggered successfully |  -  |
**400** | Invalid request or pipeline not cron-based |  -  |
**403** | Insufficient permissions |  -  |
**404** | Pipeline not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **updatePipeline**
> ModelsPipelineConfigV2 updatePipeline(updatePipelineRequest)

Update an existing pipeline with the specified configuration

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiUpdatePipelineRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiUpdatePipelineRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Request body for updating a pipeline
  updatePipelineRequest: null,
};

const data = await apiInstance.updatePipeline(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePipelineRequest** | **UpdatePipelineRequest**| Request body for updating a pipeline |
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**ModelsPipelineConfigV2**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pipeline updated successfully |  -  |
**400** | Invalid JSON request body |  -  |
**403** | Node config overrides or failure_settings are not enabled for this organization |  -  |
**500** | Failed to update pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **updatePipelineEdge**
> void updatePipelineEdge(updatePipelineEdgeRequest)

Enable or disable a pipeline edge

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiUpdatePipelineEdgeRequest } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiUpdatePipelineEdgeRequest = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Edge ID
  edgeId: "edge_id_example",
    // Request body
  updatePipelineEdgeRequest: null,
};

const data = await apiInstance.updatePipelineEdge(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePipelineEdgeRequest** | **UpdatePipelineEdgeRequest**| Request body |
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined
 **edgeId** | [**string**] | Edge ID | defaults to undefined


### Return type

**void**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Edge updated successfully |  -  |
**400** | Invalid JSON request body |  -  |
**404** | Edge not found in pipeline |  -  |
**500** | Failed to update pipeline edge |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)

# **updatePipelineV1**
> ModelsPipeline updatePipelineV1(updatePipelineV1Request)

Update pipeline

### Example


```typescript
import { createConfiguration, PipelinesApi } from '';
import type { PipelinesApiUpdatePipelineV1Request } from '';

const configuration = createConfiguration();
const apiInstance = new PipelinesApi(configuration);

const request: PipelinesApiUpdatePipelineV1Request = {
    // Organization ID
  organizationId: "organization_id_example",
    // Pipeline ID
  pipelineId: "pipeline_id_example",
    // Request body for updating a pipeline
  updatePipelineV1Request: null,
};

const data = await apiInstance.updatePipelineV1(request);
console.log('API called successfully. Returned data:', data);
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePipelineV1Request** | **UpdatePipelineV1Request**| Request body for updating a pipeline |
 **organizationId** | [**string**] | Organization ID | defaults to undefined
 **pipelineId** | [**string**] | Pipeline ID | defaults to undefined


### Return type

**ModelsPipeline**

### Authorization

[ApiKeyAuth](README.md#ApiKeyAuth), [Bearer](README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response body for updating a pipeline |  -  |
**400** | Invalid JSON request body |  -  |
**500** | Failed to update pipeline |  -  |

[[Back to top]](#) [[Back to API list]](README.md#documentation-for-api-endpoints) [[Back to Model list]](README.md#documentation-for-models) [[Back to README]](README.md)


