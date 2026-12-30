

# MlflowExperimentsAuthConfig

Authentication mode and credentials for the MLflow server.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authType** | [**AuthTypeEnum**](#AuthTypeEnum) |  |  |
|**basic** | [**MlflowExperimentsAuthBasicVariant**](MlflowExperimentsAuthBasicVariant.md) |  |  [optional] |
|**bearer** | [**MlflowExperimentsAuthBearerVariant**](MlflowExperimentsAuthBearerVariant.md) |  |  [optional] |
|**none** | **Object** |  |  [optional] |



## Enum: AuthTypeEnum

| Name | Value |
|---- | -----|
| NONE | &quot;none&quot; |
| BASIC | &quot;basic&quot; |
| BEARER | &quot;bearer&quot; |



