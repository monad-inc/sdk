

# RoutesV3AlertRuleResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**active** | **Boolean** |  |  [optional] |
|**createdAt** | **String** |  |  [optional] |
|**description** | **String** |  |  [optional] |
|**id** | **String** |  |  [optional] |
|**invertSelection** | **Boolean** |  |  [optional] |
|**managedBy** | **ModelsManagedBy** |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**organizationId** | **String** |  |  [optional] |
|**pipelineIds** | **List&lt;String&gt;** |  |  [optional] |
|**refireWindow** | **String** | RefireWindow is how often an open incident notifies again. Omitted means the default, about every hour. |  [optional] |
|**resourceMetadata** | [**ConnectormetaResourceMetadata**](ConnectormetaResourceMetadata.md) |  |  [optional] |
|**ruleConfig** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**severity** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** | TODO(ENG-11020): drop omitempty once tagging is GA; it matches pipelines meanwhile. |  [optional] |
|**type** | **String** |  |  [optional] |
|**updatedAt** | **String** |  |  [optional] |



