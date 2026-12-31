

# RoutesV3CreateAlertRuleRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**active** | **Boolean** | Active indicates whether the alert rule is active |  [optional] |
|**description** | **String** | Description of the alert rule |  [optional] |
|**invertSelection** | **Boolean** | InvertSelection reads pipeline_ids and tags as an exclude-list instead of an include-list, so the rule applies to all pipelines except those selected. An empty selection still means all pipelines either way. |  [optional] |
|**name** | **String** | Name of the alert rule |  [optional] |
|**pipelineIds** | **List&lt;String&gt;** | Pipeline IDs that this alert rule applies to |  [optional] |
|**refireWindow** | **String** | RefireWindow is how often an open incident notifies again. Must be one of \&quot;4h\&quot;, \&quot;12h\&quot;, \&quot;24h\&quot;, \&quot;48h\&quot;, \&quot;72h\&quot;, \&quot;144h\&quot;. Null or omitted means the default, about every hour. Only for rule types whose metadata has lifecycle \&quot;incident\&quot;. |  [optional] |
|**ruleConfig** | **Map&lt;String, Object&gt;** | RuleConfig contains the configuration for the alert rule |  [optional] |
|**severity** | **String** | Severity level of the alert. Must be one of \&quot;critical\&quot;, \&quot;high\&quot;, \&quot;medium\&quot;, \&quot;low\&quot;, \&quot;info\&quot;. |  [optional] |
|**tags** | **List&lt;String&gt;** | Tags (names) whose pipelines this alert rule also applies to. Only for rule types whose metadata has supports_tag_targeting. |  [optional] |
|**type** | **String** | Type of the alert rule |  [optional] |



