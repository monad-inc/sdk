

# RoutesV2UpdatePipelineRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**description** | **String** |  |  [optional] |
|**edges** | [**List&lt;RoutesV2PipelineRequestEdge&gt;**](RoutesV2PipelineRequestEdge.md) |  |  [optional] |
|**enabled** | **Boolean** |  |  [optional] |
|**failureSettings** | **Object** | FailureSettings: omitted leaves them unchanged; null clears them. Requires the dead_letters feature unless null. |  [optional] |
|**name** | **String** |  |  [optional] |
|**nodes** | [**List&lt;RoutesV2PipelineRequestNode&gt;**](RoutesV2PipelineRequestNode.md) |  |  [optional] |
|**tags** | **List&lt;String&gt;** | Tags: nil leaves tags unchanged; a set replaces them; [] clears them. |  [optional] |



