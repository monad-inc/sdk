

# PipelinesStatus


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**averageSizeEgressed** | **Integer** |  |  [optional] |
|**averageSizeIngested** | **Integer** |  |  [optional] |
|**deadLetterSink** | [**DatastoreDeadLetterSinkStatus**](DatastoreDeadLetterSinkStatus.md) |  |  [optional] |
|**edges** | [**List&lt;ModelsPipelineEdgeStatus&gt;**](ModelsPipelineEdgeStatus.md) |  |  [optional] |
|**egress** | [**ModelsDataUsage**](ModelsDataUsage.md) |  |  [optional] |
|**errors** | **Integer** |  |  [optional] |
|**ingress** | [**ModelsDataUsage**](ModelsDataUsage.md) |  |  [optional] |
|**lastIngestedTime** | **String** |  |  [optional] |
|**lastUpdatedAt** | **String** |  |  [optional] |
|**nodes** | [**List&lt;ModelsPipelineNodeStatus&gt;**](ModelsPipelineNodeStatus.md) |  |  [optional] |
|**organizationId** | **String** |  |  [optional] |
|**organizationName** | **String** |  |  [optional] |
|**pipelineId** | **String** |  |  [optional] |
|**pipelineName** | **String** |  |  [optional] |
|**progress** | [**ModelsProgressEntries**](ModelsProgressEntries.md) |  |  [optional] |
|**status** | **ModelsPipelineStatusValue** |  |  [optional] |
|**stream** | [**ModelsPipelineStreamInfo**](ModelsPipelineStreamInfo.md) |  |  [optional] |
|**warning** | [**ModelsPipelineStatusWarning**](ModelsPipelineStatusWarning.md) |  |  [optional] |



