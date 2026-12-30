

# IocThreatListSource

Source selects the threat list and the IOC types to collect from it.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**cryptominer** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**firstStageDeliveryVectors** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**infostealer** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**iot** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**linux** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**maliciousNetworkInfrastructure** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**malware** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**mobile** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**osx** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**phishing** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**ransomware** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**threatActor** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**threatListId** | [**ThreatListIdEnum**](#ThreatListIdEnum) |  |  |
|**trending** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |
|**vulnerabilityWeaponization** | [**IocListSelection**](IocListSelection.md) |  |  [optional] |



## Enum: ThreatListIdEnum

| Name | Value |
|---- | -----|
| RANSOMWARE | &quot;ransomware&quot; |
| MALICIOUS_NETWORK_INFRASTRUCTURE | &quot;malicious-network-infrastructure&quot; |
| MALWARE | &quot;malware&quot; |
| THREAT_ACTOR | &quot;threat-actor&quot; |
| TRENDING | &quot;trending&quot; |
| MOBILE | &quot;mobile&quot; |
| OSX | &quot;osx&quot; |
| LINUX | &quot;linux&quot; |
| IOT | &quot;iot&quot; |
| CRYPTOMINER | &quot;cryptominer&quot; |
| PHISHING | &quot;phishing&quot; |
| FIRST_STAGE_DELIVERY_VECTORS | &quot;first-stage-delivery-vectors&quot; |
| VULNERABILITY_WEAPONIZATION | &quot;vulnerability-weaponization&quot; |
| INFOSTEALER | &quot;infostealer&quot; |



