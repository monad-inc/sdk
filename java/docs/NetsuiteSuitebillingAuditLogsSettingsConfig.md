

# NetsuiteSuitebillingAuditLogsSettingsConfig

NetSuite SuiteBilling Audit Logs settings

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** | NetSuite account ID / realm (e.g. \&quot;1234567\&quot; or \&quot;1234567_SB1\&quot; for a sandbox). Used to build the per-account SuiteTalk host (https://&lt;account&gt;.suitetalk.api.netsuite.com). |  |
|**backfillStartTime** | **String** | Date to start fetching data from in RFC 3339 format. If not specified, the first sync starts from now; all syncs thereafter are incremental. |  [optional] |
|**certificateId** | **String** | Certificate ID of the public certificate uploaded to NetSuite for this integration. Sent as the &#x60;kid&#x60; header of the signed JWT. |  |
|**recordTypeIds** | **List&lt;String&gt;** | Numeric NetSuite record-type internal IDs to scope the SystemNote audit trail to the SuiteBilling records (Subscription, SubscriptionLine, BillingAccount, BillingSchedule, Invoice, PricePlan, etc.). At least one is required so the connector never pulls the entire SystemNote table. |  |
|**useSyntheticData** | **Boolean** | Generate synthetic demo data instead of connecting to NetSuite. |  [optional] |



