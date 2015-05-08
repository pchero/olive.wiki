
![Basic concept](http://pchero21.com/wp-content/uploads/2015/05/olive_concept.png)

## Campaign
Campaign.
<pre>
    -- identity
    uuid        varchar(255)    unique,
    
    -- information
    detail                      varchar(1023),      -- description
    name                        varchar(255),       -- campaign name
    status      varchar(10)     default "stop",     -- status(stop/start/starting/stopping/force_stopping)
    status_code int             default 0,          -- status code(stop(0), start(1), pause(2), stopping(10), starting(11), pausing(12)
    create_agent_id             varchar(255),       -- create agent uuid
    delete_agent_id             varchar(255),       -- delete agent uuid
    update_property_agent_id    varchar(255),       -- last propery update agent uuid
    update_status_agent_id      varchar(255),       -- last status update agent uuid
    
    -- resources
    agent_group varchar(255),                       -- agent group uuid
    plan_uuid   varchar(255),                       -- plan uuid
    dlma_uuid   varchar(255),                       -- dial_list_ma uuid
    trunk_group varchar(255),                       -- trunk group uuid

    -- timestamp. UTC.
    tm_create           datetime(6),   -- create time.
    tm_delete           datetime(6),   -- delete time.
    tm_update_property  datetime(6),   -- last property update time.(Except status)
    tm_update_status    datetime(6),   -- last status updated time.
</pre>

## Agent
When customer answered to call, then call will be transferred to agent.
<pre>
    -- information
    id                  varchar(255)    not null unique,    -- login id
    password            varchar(1023)   not null,           -- login passwd
    name                varchar(255),                       -- agent name
    status              varchar(255)    default "logout",   -- status(logout, ready, not ready, busy, after call work)    
    desc_admin          varchar(1023),                      -- description(for administrator)
    desc_user           varchar(1023),                      -- description(for agent itself)
    
    -- ownership
    create_agent_id   varchar(255),   -- create user
    update_agent_id   varchar(255),
    
    -- timestamp
    tm_info_update      datetime(6),    -- last agent info modified time
    tm_create           datetime(6),    -- created time.
    tm_delete           datetime(6),    -- deleted time.
    tm_status_update    datetime(6),    -- last status changed time.    
</pre>

## Plan
Dial strategy. 
<pre>
    -- identity
    uuid        varchar(255) unique not null, 
    name        varchar(255),           -- plan name
    detail      varchar(1023),          -- description
    
    -- strategy
    dial_mode       varchar(255),       -- dial mode(desktop, power, predictive, robo, sms)
    dial_timeout    int default 30000,  -- no answer hangup timeout(30000 ms = 30 second)
    caller_id       varchar(255),       -- caller
    answer_handle   varchar(255),       -- answer handling.(all, human_only, human_possible)
    dl_end_handle   varchar(255),       -- stratery when it running out dial list(keep_running, stop, next_campaign)
    next_camp_uuid  varchar(255),       -- next campaign uuid. work only if dl_end_handle set to "next_campaign", (it will run after fisnish dl_list)
    retry_delay     varchar(255),       -- retry delaytime(ms)
    
    -- retry number
    max_retry_cnt_1     int default 5,  -- max retry count for dial number 1
    max_retry_cnt_2     int default 5,  -- max retry count for dial number 2
    max_retry_cnt_3     int default 5,  -- max retry count for dial number 3
    max_retry_cnt_4     int default 5,  -- max retry count for dial number 4
    max_retry_cnt_5     int default 5,  -- max retry count for dial number 5
    max_retry_cnt_6     int default 5,  -- max retry count for dial number 6
    max_retry_cnt_7     int default 5,  -- max retry count for dial number 7
    max_retry_cnt_8     int default 5,  -- max retry count for dial number 8

    -- ownership
    create_agent_id           varchar(255),       -- create agent uuid
    delete_agent_id           varchar(255),       -- delete agent uuid
    update_property_agent_id  varchar(255),       -- last propery update agent uuid
    
    -- timestamp. UTC.
    tm_create           datetime(6),    -- create time.
    tm_delete           datetime(6),    -- delete time.
    tm_update_property  datetime(6),    -- last property update time.(Except status)
    tm_update_status    datetime(6),    -- last status updated time.
</pre>

## Dial list
Customer list.
<pre>
    -- identity
    uuid        varchar(255)    unique,     -- dl uuid
    
    -- information
    name            varchar(255),                   -- Can be null
    detail          varchar(255),
    uui             text,                           -- user-user information
    status          varchar(255) default "idle",    -- dial list status. ("idle", "dialing", ...)
    
    -- current dialing
    dialing_camp_uuid       varchar(255),       -- dialing campaign_uuid
    dialing_chan_unique_id  varchar(255),       -- dialing channel unique id.
    
    -- numbers.
    number_1    varchar(255),       -- tel number 1
    number_2    varchar(255),       -- tel number 2
    number_3    varchar(255),       -- tel number 3
    number_4    varchar(255),       -- tel number 4
    number_5    varchar(255),       -- tel number 5
    number_6    varchar(255),       -- tel number 6
    number_7    varchar(255),       -- tel number 7
    number_8    varchar(255),       -- tel number 8
    
    -- other address.
    email       text,

    -- try counts.
    trycnt_1    int default 0,      -- try count for tel number 1
    trycnt_2    int default 0,      -- try count for tel number 2
    trycnt_3    int default 0,      -- try count for tel number 3
    trycnt_4    int default 0,      -- try count for tel number 4
    trycnt_5    int default 0,      -- try count for tel number 5
    trycnt_6    int default 0,      -- try count for tel number 6
    trycnt_7    int default 0,      -- try count for tel number 7
    trycnt_8    int default 0,      -- try count for tel number 8

    -- last dial result
    res_dial        varchar(255),   -- last dial result.(no answer, answer, busy, ...)
    res_hangup      varchar(255),   -- last route result after answer.(routed, agent busy, no route place, ...)

    -- timestamp. UTC.
    tm_create       datetime(6),   -- create time
    tm_delete       datetime(6),   -- delete time
    tm_update       datetime(6),   -- last update time
    tm_last_dial    datetime(6),   -- last tried dial time
</pre>
