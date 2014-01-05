The friendica API aims to be compatible to the [StatusNet API](http://status.net/wiki/Twitter-compatible_API) which aims to be compatible to the [Twitter API 1.0](https://dev.twitter.com/docs/api/1). 

Please refer to the linked documentation for further information.

## Implemented API calls

### General
#### Unsupported parameters
* include_entities: Implementing this could be much work, so it will be done later
* include_rts: Retweets in friendica are implemented in a different way
* include_my_retweet: Retweets in friendica are implemented in a different way

### account/verify_credentials
#### not yet implemented
* skip_status

#### Unsupported parameters
* include_entities

### statuses/update
#### Parameters
* title: Title of the status
* status: Status in text format
* htmlstatus: Status in HTML format
* in_reply_to_status_id
* lat: latitude
* long: longitude
* media: image data

#### not yet implemented
* place_id
* display_coordinates
* trim_user

#### Unsupported parameters
* include_entities

### statuses/update_with_media
#### Parameters
* title: Title of the status
* status: Status in text format
* htmlstatus: Status in HTML format
* in_reply_to_status_id
* lat: latitude
* long: longitude
* media: image data

#### not yet implemented
* place_id
* display_coordinates
* trim_user

#### Unsupported parameters
* include_entities

### users/show
#### Parameters
* user_id: id of the user 
* screen_name: screen name (for technical reasons, this value is not unique!)

#### Unsupported parameters
* include_entities 

### statuses/home_timeline
#### Parameters
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### not yet implemented
* trim_user 
* contributor_details 

#### Unsupported parameters
* include_rts 
* include_entities 

### statuses/friends_timeline
#### Parameters
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### not yet implemented
* trim_user 
* contributor_details 

#### Unsupported parameters
* include_rts 
* include_entities 

### statuses/public_timeline
#### Parameters
* count: Items per page (default: 20)
* page: page number
* since_id: minimal id
* max_id: maximum id
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### not yet implemented
* trim_user 

#### Unsupported parameters
* include_entities 

### statuses/show
#### Parameters
* id: message number
* conversation: if set to "1" show all messages of the conversation with the given id

#### not yet implemented
* trim_user 

#### Unsupported parameters
* include_my_retweet 
* include_entities 

### statuses/retweet
#### Parameters
* id: message number

#### not yet implemented
* trim_user 

#### Unsupported parameters
* include_entities 

### statuses/destroy
#### Parameters
* id: message number

#### not yet implemented
* trim_user 
* include_entities 

#### Unsupported parameters

### statuses/mentions
#### Parameters
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number

#### not yet implemented
* trim_user 
* contributor_details 

#### Unsupported parameters
* include_rts 
* include_entities 

### statuses/replies
#### Parameters
* count: Items per page (default: 20)
* page: page number
* since_id: minimal id
* max_id: maximum id

#### not yet implemented
* trim_user 
* contributor_details 

#### Unsupported parameters
* include_rts 
* include_entities 

### statuses/user_timeline
#### Parameters
* user_id
* screen_name
* since_id: minimal id
* count: Items per page (default: 20)
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### not yet implemented
* trim_user 
* contributor_details 

#### Unsupported parameters
* include_rts 
* include_entities 

### favorites
#### Parameters
* count: Items per page (default: 20)
* page: page number

#### not yet implemented
* since_id 
* max_id 

#### Unsupported parameters
* user_id
* screen_name 
* include_entities

Favorites aren't displayed to other users, so "user_id" and "screen_name". So setting this value will result in an empty array.

### account/rate_limit_status

### help/test

### statuses/friends
#### not yet implemented
* cursor 
* include_entities 

#### Unsupported parameters
* user_id 
* screen_name 

Friendica doesn't allow showing friends of other users.

### statuses/followers
#### not yet implemented
* cursor 

#### Unsupported parameters
* user_id 
* screen_name 
* include_entities 

Friendica doesn't allow showing followers of other users.

### statusnet/config

### statusnet/version

### friends/ids
#### not yet implemented
* cursor 
* stringify_ids  

#### Unsupported parameters
* user_id 
* screen_name 

Friendica doesn't allow showing friends of other users.

### followers/ids
#### not yet implemented
* cursor 
* stringify_ids  

#### Unsupported parameters
* user_id 
* screen_name 

Friendica doesn't allow showing followers of other users.

### direct_messages/new
#### Parameters
* user_id
* screen_name
* text
* replyto: ID of the replied direct message
* title: Title of the direct message

### direct_messages/conversation
Shows all direct messages of a conversation
#### Parameters
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"
* uri: URI of the conversation

### direct_messages/all
#### Parameters
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

### direct_messages/sent
#### Parameters
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

#### not yet implemented
* max_id 

#### Unsupported parameters
* include_entities 

### direct_messages
#### Parameters
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

#### not yet implemented
* max_id 
* skip_status 

#### Unsupported parameters
* include_entities 

### oauth/request_token
#### Parameters
* oauth_callback 

#### Unsupported parameters
* x_auth_access_type 

### oauth/access_token
#### Parameters
* oauth_verifier 

#### Unsupported parameters
* x_auth_password 
* x_auth_username 
* x_auth_mode 

## Not Implemented API calls
The following list is extracted from the [API source file](https://github.com/friendica/friendica/blob/master/include/api.php) (at the very bottom):
* favorites/create
* favorites/destroy
* statuses/retweets_of_me
* friendships/create
* friendships/destroy
* friendships/exists
* friendships/show
* account/update_location
* account/update_profile_background_image
* account/update_profile_image
* blocks/create
* blocks/destroy

The following are things from the Twitter API also not implemented in StatusNet:
* statuses/retweeted_to_me
* statuses/retweeted_by_me
* direct_messages/destroy
* account/end_session
* account/update_delivery_device
* notifications/follow
* notifications/leave
* blocks/exists
* blocks/blocking
* lists

## Usage Examples
### BASH / cURL
Betamax has documentated some example API usage from a [bash script](https://en.wikipedia.org/wiki/Bash_(Unix_shell) employing [curl](https://en.wikipedia.org/wiki/CURL) (see [his posting](https://betamax65.de/display/betamax65/43539)).

    /usr/bin/curl -u USER:PASS https://YOUR.FRIENDICA.TLD/api/statuses/update.xml -d source="some source id" -d status="the status you want to post"

### Python
The [RSStoFriedika](https://github.com/pafcu/RSStoFriendika) code can be used as an example of how to use the API with python. The lines for posting are located at [line 21](https://github.com/pafcu/RSStoFriendika/blob/master/RSStoFriendika.py#L21) and following.

    def tweet(server, message, group_allow=None):
        url = server + '/api/statuses/update'
        urllib2.urlopen(url, urllib.urlencode({'status': message,'group_allow[]':group_allow}, doseq=True))