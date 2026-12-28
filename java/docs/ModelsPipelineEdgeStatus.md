

# ModelsPipelineEdgeStatus


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bytesFiltered** | **Integer** |  |  [optional] |
|**bytesPassed** | **Integer** |  |  [optional] |
|**deadLetterRecordsHeld** | **Integer** | DeadLetterRecordsHeld counts the dead letters held as of now, whatever the requested time range. Nil means unknown. A record can be counted twice if it was dead-lettered again after a failed publish. With a dead-letter sink, a small count can be records on their way to it. Records on shards draining after a scale-down are not counted. |  [optional] |
|**edgeId** | **String** |  |  [optional] |
|**recordsDeadLettered** | **Integer** |  |  [optional] |
|**recordsFiltered** | **Integer** |  |  [optional] |
|**recordsPassed** | **Integer** |  |  [optional] |



