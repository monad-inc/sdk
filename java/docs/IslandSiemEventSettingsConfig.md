

# IslandSiemEventSettingsConfig

Island Enterprise Browser SIEM event settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**auditId** | **String** | Audit ID identifying the SIEM connector&#39;s server-side queue: the last segment of the endpoint URL the Generic SIEM Integration shows (.../Audits/&lt;audit id&gt;). One Audit ID &#x3D; one queue &#x3D; one drain worker; multiple queues require multiple input instances. |  |
|**siemKey** | [**ModelsSecret**](ModelsSecret.md) |  |  |
|**useSyntheticData** | **Boolean** |  |  [optional] |



