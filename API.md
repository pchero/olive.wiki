
# **olive API Instruction**
All operations must be authenticated user access.
Please note a self-signed server certificate is used.

## Index
### [Campaiagn](#httpsuricampaigns)
- [GET https://\<URI>/campaigns](#get-httpsuricampaigns)
- [POST https://\<URI>/campaigns](#post-httpsuricampaigns)

### [Specified Campaign](#httpsuricampaignscampaign_uuid)
- [GET https://\<URI>/campaigns](#get-httpsuricampaignscampaign_uuid)
- [PUT https://\<URI>/campaigns](#put-httpsuricampaignscampaign_uuid)
- [DELETE https://\<URI>/campaigns](#delete-httpsuricampaignscampaign_uuid)

### [Agent](#httpsuriagents)
- [GET https://\<URI>/agents](#get-httpsuriagents)
- [POST https://\<URI>/agents](#post-httpsuriagents)

### [Specified Agent](#httpsuriagentsagent_id)
- [GET https://\<URI>/agents/\<agent_id>](#get-httpsuriagentsagent_id)
- [PUT https://\<URI>/agents/\<agent_id>](#put-httpsuriagentsagent_id)
- [DELETE https://\<URI>/agents/\<agent_id>](#delete-httpsuriagentsagent_id)

### [Plan](#httpsuriplans)
- [GET https://\<URI>/plans](#get-httpsuriplans)
- [POST https://\<URI>/plans](#post-httpsuriplans)

### [SpecifiedPlan](#httpsuriplansplan_uuid)
- [GET https://\<URI>/plans/\<plan_uuid>](#get-httpsuriplansplan_uuid)
- [PUT https://\<URI>/plans/\<plan_uuid>](#put-httpsuriplansplan_uuid)
- [DELETE https://\<URI>/plans/\<plan_uuid>](#delete-httpsuriplansplan_uuid)

### [Dial-lists](#httpsuridial-lists)
- [GET https://\<URI>/dial-lists](#get-httpsuridial-lists)
- [POST https://\<URI>/dial-lists](#post-httpsuridial-lists)

### [Specified Dial-lists](#httpsuridial-listsdial_list_uuid)
- [GET https://\<URI>/dial-lists/\<dial_list_uuid>](#get-httpsuridial-listsdial_list_uuid)
- [POST https://\<URI>/dial-lists/\<dial_list_uuid>](#post-httpsuridial-listsdial_list_uuid)
- [PUT https://\<URI>/dial-lists/\<dial_list_uuid>](#put-httpsuridial-listsdial_list_uuid)
- [DELETE https://\<URI>/dial-lists/\<dial_list_uuid>](#delete-httpsuridial-listsdial_list_uuid)

### [Dial info](#httpsuridial-listsdial_list_uuiddl_uuid)
- [GET https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>](#get-httpsuridlsdial_list_uuiddl_uuid)
- [PUT https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>](#put-httpsuridlsdial_list_uuiddl_uuid)
- [DELETE https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>](#delete-httpsuridlsdial_list_uuiddl_uuid)

### [Peer](#httpsuripeers)
- [GET https://\<URI>/peers](#get-httpsuripeers)
- [POST https://\<URI>/peers](#post-httpsuripeers)

### [Specified peer](#httpsuripeerspeer_name)
- [GET https://\<URI>/peers/\<peer_name>](#get-httpsuripeerspeer_name)
- [PUT https://\<URI>/peers/\<peer_name>](#put-httpsuripeerspeer_name)
- [DELETE https://\<URI>/peers/\<peer_name>](#delete-httpsuripeerspeer_name)

### [Dialing](#httpsuridialings)
- [GET https://\<URI>/dialings](#get-httpsuridialings)

Example

`curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns`

# https://\<URI>/campaigns
## GET https://\<URI>/campaigns
####Description
Listing campaigns
Get a list of campaigns. Not deleted only.

#### Parameters

#### Returns
List of campaign information.

#### Example
<pre>
curl -k -X GET -u admin:1234 https://127.0.0.1:8081/campaigns
</pre>

<pre>
{"result": 1, "message": [{"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:12:47.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-2a3f1370-ba40-482f-a7bb-8b88ca49d4e4", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, {"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 20:59:58.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-8e8d1ea6-1cff-4424-8929-cc71fe3d4f83", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, {"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:01:48.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-b8738a49-2f08-4d67-a267-b0ab83703147", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, {"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:12:36.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-e6fa551f-3d13-4bb2-bceb-a243bed4e787", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, {"detail": null, "create_agent_id": null, "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "start", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": null, "tm_create": null, "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": null, "uuid": "campaign-8cd1d05b-ad45-434f-9fde-4de801dee1c7", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": null, "update_property_agent_id": null, "update_status_agent_id": null, "tm_delete": null}], "timestamp": "2015-05-07T21:17:15Z"}
</pre>


####See also
- [Back to Index](#index)

## POST https://\<URI>/campaigns
####Description
Create a new campaign.

#### Parameters

#### Returns
Created campaign information.

#### Example
<pre>
curl -k -X POST -u admin:1234 https://127.0.0.1:8081/campaigns -d '{"detail": null, "create_agent_id": null, "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": null, "tm_create": null, "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": null, "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": null, "update_property_agent_id": null, "update_status_agent_id": null, "tm_delete": null}'
</pre>

<pre>
{"result": 1, "message": {"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:12:47.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-2a3f1370-ba40-482f-a7bb-8b88ca49d4e4", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, "timestamp": "2015-05-07T21:12:47Z"}
</pre>

####See also
- [Back to Index](#index)

# https://\<URI>/campaigns/\<campaign_uuid>

## GET https://\<URI>/campaigns/\<campaign_uuid>
#### Description
Get specified campaign info.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X GET -u admin:1234 https://127.0.0.1:8081/campaigns/camp-b8738a49-2f08-4d67-a267-b0ab83703147
</pre>

<pre>
{"result": 1, "message": {"detail": "null", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:01:48.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "0000-00-00 00:00:00.000000", "uuid": "camp-b8738a49-2f08-4d67-a267-b0ab83703147", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "null", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, "timestamp": "2015-05-07T21:19:35Z"}
</pre>

## PUT https://\<URI>/campaigns/\<campaign_uuid>
#### Description
Update specified campaign info.

#### Parameters

#### Returns
Updated campaign info.

#### Example
<pre>
curl -k -X PUT -u admin:1234 https://127.0.0.1:8081/campaigns/camp-b8738a49-2f08-4d67-a267-b0ab83703147 -d '{"detail": "Test put method."}'
</pre>

<pre>
{"result": 1, "message": {"detail": "Test put method.", "create_agent_id": "admin", "name": "sample_campaign", "plan_uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "status": "stop", "dlma_uuid": "dl-e276d8be-a558-4546-948a-f99913a7fea2", "tm_update_status": "0000-00-00 00:00:00.000000", "tm_create": "2015-05-07 21:01:48.000000", "trunk_group": "trunkgroup-445df643-f8a6-4a08-8b11-d6ca3dff4c56", "tm_update_property": "2015-05-07 21:32:43.000000", "uuid": "camp-b8738a49-2f08-4d67-a267-b0ab83703147", "agent_group": "agentgroup-51aaaafc-ba28-4bea-8e53-eaacdd0cd465", "status_code": 0, "delete_agent_id": "null", "update_property_agent_id": "admin", "update_status_agent_id": "null", "tm_delete": "0000-00-00 00:00:00.000000"}, "timestamp": "2015-05-07T21:32:43Z"}
</pre>

## DELETE https://\<URI>/campaigns/\<campaign_uuid>
#### Description
Delete specified campaign info.
Actually, not delete. Just set deleted timestamp.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X DELETE -u admin:1234 https://127.0.0.1:8081/campaigns/camp-b8738a49-2f08-4d67-a267-b0ab83703147
</pre>

<pre>
{"result": 1, "message": null, "timestamp": "2015-05-07T21:35:25Z"}
</pre>

# https://\<URI>/agents
## POST https://\<URI>/agents
#### Description
Create new agent.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X POST -u admin:1234 https://127.0.0.1:8081/agents -d '{"id": "sample_04", "status": "logout", "desc_admin": null, "password": "1234", "name": "Sample user", "desc_user": "Just sample user"}'
</pre>

<pre>
{"result": 1, "message": {"id": "sample_04", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}, "timestamp": "2015-05-07T22:16:22.598085493Z"}
</pre>

## GET https://\<URI>/agents
#### Description
List of all agents.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X GET -u admin:1234 https://127.0.0.1:8081/agents
</pre>

<pre>
{"result": 1, "message": [{"id": "admin", "status": "busy", "desc_admin": null, "password": "1234", "create_agent_id": null, "tm_delete": null, "name": null, "desc_user": null, "update_agent_id": null, "tm_info_update": null, "tm_status_update": "2015-05-05 21:32:01.000000", "tm_create": null}, {"id": "sample_01", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}, {"id": "sample_02", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}, {"id": "sample_03", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}, {"id": "sample_04", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}], "timestamp": "2015-05-07T22:18:05.817858630Z"}
</pre>

# https://\<URI>/agents/\<agent_id>
## GET https://\<URI>/agents/\<agent_id>
#### Description
Get specified agent info.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X GET -u admin:1234 https://localhost:8081/agents/sample_04
</pre>

<pre>
{"result": 1, "message": {"id": "sample_04", "status": "logout", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Just sample user", "update_agent_id": null, "tm_info_update": null, "tm_status_update": null, "tm_create": null}, "timestamp": "2015-05-09T20:34:20.118472890Z"}
</pre>

## PUT https://\<URI>/agents/\<agent_id>
#### Description
Update specified agent info.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X PUT -u admin:1234 https://localhost:8081/agents/sample_04 -d '{"status": "ready", "desc_user":"Good"}'
</pre>

<pre>
{"result": 1, "message": {"id": "sample_04", "status": "ready", "desc_admin": "null", "password": "1234", "create_agent_id": "admin", "tm_delete": null, "name": "Sample user", "desc_user": "Good", "update_agent_id": "admin", "tm_info_update": null, "tm_status_update": null, "tm_create": null}, "timestamp": "2015-05-09T20:40:26.281272726Z"}
</pre>

## DELETE https://\<URI>/agents/\<agent_id>
#### Description
Delete specified agent info.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X DELETE -u admin:1234 https://localhost:8081/agents/sample_01
</pre>

<pre>
{"result": 1, "message": null, "timestamp": "2015-05-09T21:09:39.797760687Z"}
</pre>

# https://\<URI>/plans
## GET https://\<URI>/plans
#### Description
Get list of all plans.

#### Parameters

#### Returns

#### Example
<pre>
curl -X GET -k -u admin:1234 https://localhost:8081/plans
</pre>

<pre>
{"result": 1, "message": [{"max_retry_cnt_2": 5, "dl_end_handle": null, "tm_update_property": null, "tm_create": null, "dial_mode": "predictive", "uuid": "plan-5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56", "max_retry_cnt_3": 5, "max_retry_cnt_8": 5, "detail": null, "dial_timeout": 30000, "max_retry_cnt_5": 5, "create_agent_id": null, "name": "sample_plan", "caller_id": null, "answer_handle": "all", "tm_delete": null, "max_retry_cnt_1": 5, "retry_delay": null, "max_retry_cnt_7": 5, "delete_agent_id": null, "max_retry_cnt_4": 5, "update_property_agent_id": null, "max_retry_cnt_6": 5, "tm_update_status": null}], "timestamp": "2015-05-12T23:42:53.318974021Z"}
</pre>

## POST https://\<URI>/plans
#### Description
Create new plan.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X POST -u admin:1234 https://localhost:8081/plans -d '{"name": "sample_plan_01", "dl_end_handle": null, "dial_mode": "predictive", "max_retry_cnt_1": 5, "max_retry_cnt_2": 5, "max_retry_cnt_3": 5, "max_retry_cnt_4": 5, "max_retry_cnt_5": 5, "max_retry_cnt_6": 5, "max_retry_cnt_7": 5, "max_retry_cnt_8": 5, "detail": null, "dial_timeout": 30000, "caller_id": null, "answer_handle": "all", "retry_delay": null}'
</pre>

<pre>
{"result": 1, "message": {"max_retry_cnt_2": 5, "dl_end_handle": "null", "tm_update_property": null, "tm_create": "2015-05-12 23:48:13.655125", "dial_mode": "predictive", "uuid": "plan-2db75534-c836-4549-bfc1-1e16902253b0", "max_retry_cnt_3": 5, "max_retry_cnt_8": 5, "detail": "null", "dial_timeout": 30000, "max_retry_cnt_5": 5, "create_agent_id": "admin", "name": "sample_plan_01", "caller_id": "null", "answer_handle": "all", "tm_delete": null, "max_retry_cnt_1": 5, "retry_delay": "null", "max_retry_cnt_7": 5, "delete_agent_id": null, "max_retry_cnt_4": 5, "update_property_agent_id": "admin", "max_retry_cnt_6": 5, "tm_update_status": null}, "timestamp": "2015-05-12T23:48:13.685823855Z"}
</pre>

# https://\<URI>/plans/\<plan_uuid>
## GET https://\<URI>/plans/\<plan_uuid>
#### Description
Get specified plan info

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X GET -u admin:1234 https://localhost:8081/plans/plan-2db75534-c836-4549-bfc1-1e16902253b0
</pre>

<pre>
{"result": 1, "message": {"max_retry_cnt_2": 5, "dl_end_handle": "null", "tm_update_property": null, "tm_create": "2015-05-12 23:48:13.655125", "dial_mode": "predictive", "uuid": "plan-2db75534-c836-4549-bfc1-1e16902253b0", "max_retry_cnt_3": 5, "max_retry_cnt_8": 5, "detail": "null", "dial_timeout": 30000, "max_retry_cnt_5": 5, "create_agent_id": "admin", "name": "sample_plan_01", "caller_id": "null", "answer_handle": "all", "tm_delete": null, "max_retry_cnt_1": 5, "retry_delay": "null", "max_retry_cnt_7": 5, "delete_agent_id": null, "max_retry_cnt_4": 5, "update_property_agent_id": "admin", "max_retry_cnt_6": 5, "tm_update_status": null}, "timestamp": "2015-05-12T23:50:38.721518898Z"}
</pre>

## PUT https://\<URI>/plans/\<plan_uuid>
#### Description
Update specified plan info

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X PUT -u admin:1234 https://localhost:8081/plans/plan-2db75534-c836-4549-bfc1-1e16902253b0 -d '{"detail":"API test"}'
</pre>

<pre>
{"result": 1, "message": {"max_retry_cnt_2": 5, "dl_end_handle": "null", "tm_update_property": "2015-05-12 23:52:50.162432", "tm_create": "2015-05-12 23:48:13.655125", "dial_mode": "predictive", "uuid": "plan-2db75534-c836-4549-bfc1-1e16902253b0", "max_retry_cnt_3": 5, "max_retry_cnt_8": 5, "detail": "API test", "dial_timeout": 30000, "max_retry_cnt_5": 5, "create_agent_id": "admin", "name": "sample_plan_01", "caller_id": "null", "answer_handle": "all", "tm_delete": null, "max_retry_cnt_1": 5, "retry_delay": "null", "max_retry_cnt_7": 5, "delete_agent_id": null, "max_retry_cnt_4": 5, "update_property_agent_id": "admin", "max_retry_cnt_6": 5, "tm_update_status": null}, "timestamp": "2015-05-12T23:52:50.208085931Z"}
</pre>

## DELETE https://\<URI>/plans/\<plan_uuid>
#### Description
Delete specified plan info

#### Parameters

#### Returns

#### Example
<pre>
curl -k -X DELETE -u admin:1234 https://localhost:8081/plans/plan-2db75534-c836-4549-bfc1-1e16902253b0
</pre>

<pre>
{"result": 1, "message": null, "timestamp": "2015-05-12T23:54:26.344159320Z"}
</pre>

# https://\<URI>/dial-lists
## GET https://\<URI>/dial-lists
#### Description
Get list all of dial-lists.

#### Parameters

#### Returns

#### Example

## POST https://\<URI>/dial-lists
#### Description
Create new dial-lists.

#### Parameters

#### Returns

#### Example

# https://\<URI>/dial-lists/\<dial_list_uuid>
## GET https://\<URI>/dial-lists/\<dial_list_uuid>
#### Description
Get all dial-list of dial-lists.

#### Parameters

#### Returns

#### Example

## POST https://\<URI>/dial-lists/\<dial_list_uuid>
#### Description
Create(Add) new dial-list

#### Parameters

#### Returns

#### Example

## DELETE https://\<URI>/dial-lists/\<dial_list_uuid>
#### Description
Delete dial-list

#### Parameters

#### Returns

#### Example

## PUT https://\<URI>/dial-lists/\<dial_list_uuid>
#### Description
Update dial-list.

#### Parameters

#### Returns

#### Example

# https://\<URI>/dls/\<dial_list_uuid>
## GET https://\<URI>/dls/\<dial_list_uuid>
#### Description
Get all dl(dial info) info

#### Parameters

#### Returns

#### Example

## POST https://\<URI>/dls/\<dial_list_uuid>
#### Description
Create and add dl(dial info) info

#### Parameters

#### Returns

#### Example

# https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>
## GET https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>
#### Description
Get dl(dial info) info

#### Parameters

#### Returns

#### Example

## DELETE https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>
#### Description
Delete dl(dial info) info

#### Parameters

#### Returns

#### Example

## PUT https://\<URI>/dls/\<dial_list_uuid>/\<dl_uuid>
#### Description
Update dl(dial info) info

#### Parameters

#### Returns

#### Example

# https://\<URI>/peers
## GET https://\<URI>/peers
#### Description
Get list of all peers.

#### Parameters

#### Returns

#### Example

## POST https://\<URI>/peers
#### Description
Create new peer.

#### Parameters

#### Returns

#### Example

# https://\<URI>/peers/\<peer_name>
## GET https://\<URI>/peers/\<peer_name>
#### Description
Get detail peer info.

#### Parameters

#### Returns

#### Example

## PUT https://\<URI>/peers/\<peer_name>
#### Description
Update peer info.

#### Parameters

#### Returns

#### Example

## DELETE https://\<URI>/peers/\<peer_name>
#### Description
Delete detail peer info.

#### Parameters

#### Returns

#### Example

# https://\<URI>/dialings
## GET https://\<URI>/dialings
#### Description
Get list of dialing.

#### Parameters

#### Returns

#### Example