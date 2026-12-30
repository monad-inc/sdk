

# MlflowExperimentsSettingsConfig

MLflow Experiments settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**auth** | [**MlflowExperimentsAuthConfig**](MlflowExperimentsAuthConfig.md) |  |  |
|**backfillStartTime** | **String** | Date to start fetching data from (ISO 8601 / RFC 3339). |  [optional] |
|**baseUrl** | **String** | Base URL of the MLflow tracking server. Must use HTTPS. Example: https://mlflow.example.com |  |
|**rateLimit** | [**ModelsInputRateLimit**](ModelsInputRateLimit.md) |  |  [optional] |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to the real data source. |  [optional] |



