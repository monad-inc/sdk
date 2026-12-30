

# AwsConfigInventoryAuthConfig

Authentication method (IAM role or static credentials) and associated credentials.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**iamRole** | [**AwsConfigInventoryIAMRoleVariant**](AwsConfigInventoryIAMRoleVariant.md) |  |  [optional] |
|**staticCredentials** | [**AwsConfigInventoryStaticCredentialsVariant**](AwsConfigInventoryStaticCredentialsVariant.md) |  |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| IAM_ROLE | &quot;iam_role&quot; |
| STATIC_CREDENTIALS | &quot;static_credentials&quot; |



