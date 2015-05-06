
# **olive API Instruction**
All operations must be authenticated user access.
Please note a self-signed server certificate is used.

### for olive-0.0.1

## Index
### Campaign
- [GET https://\<URI>/campaigns](#test)

Example

`curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns`

# https://\<URI>/campaigns
## GET https://\<URI>/campaigns
####Description
Listing campaigns
Get a list of campaigns. Not deleted only.

#### Parameters

#### Returns

#### Example
`curl -k -v -X GET -u <user>:<password> https://hostname:port/campaigns`

####See also
- [Back to Index](#index)

## POST https://\<URI>/campaigns
####Description
Create a new campaign.

#### Parameters

#### Returns

#### Example
<pre>
curl -k -v -X POST -u <user>:<password> https://hostname:port/campaigns
</pre>

####See also
- [Back to Index](#index)

# https://\<URI>/campaigns/\<campaign_uuid>

### GET https://\<URI>/campaigns/\<campaign_uuid>
#### Description
Get specified campaign info.

#### Parameters

#### Returns

#### Example
<pre>
</pre>

# https://\<URI>/agents
### GET https://\<URI>/agents
#### Description
Get a list of agents.

#### Parameters

#### Returns

#### Example
<pre>
</pre>

# https://\<URI>/agents/\<agent_id>

# https://\<URI>/plans

# https://\<URI>/plans/\<plan_uuid>

# https://\<URI>/dial-lists

# https://\<URI>/dial-lists/\<dial-list-uuid>

# https://\<URI>/peers/

# https://\<URI>/peers/\<peer_name>

# https://\<URI>/dialings
