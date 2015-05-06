
# **olive API Instruction**

### for olive-0.0.1

## campaign
###https://*/campaigns



API of olive.

All operations must be authenticated user access.
Please note a self-signed server certificate is used.

Example
<pre>
curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns
</pre>



## https://\<URI>/campaigns
### Listing campaigns
Get a list of campaigns. Not deleted only.

GET https://\<URI>/campaigns
<pre>
curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns
</pre>

### Create campaign
Create a new campaign.

POST https://\<URI>/campaigns
<pre>
curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns
</pre>

### Update campaigns
Update several campaigns.
Not supported yet.

## https://\<URI>/campaigns/\<campaign_uuid>
Get a specified campaign info.


## https://\<URI>/agents

## https://\<URI>/agents/\<agent_id>

## https://\<URI>/plans

## https://\<URI>/plans/\<plan_uuid>

## https://\<URI>/dial-lists

## https://\<URI>/dial-lists/\<dial-list-uuid>

## https://\<URI>/peers/

## https://\<URI>/peers/\<peer_name>

## https://\<URI>/dialings
