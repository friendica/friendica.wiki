The friendica API aims to be compatible to the [StatusNet API](http://status.net/wiki/Twitter-compatible_API) which aims to be compatible to the [Twitter API 1.0](https://dev.twitter.com/docs). That said, please refer to the linked documents if you need more information than what is listed here.

## Implemented API calls

_tbd_... please refer to the [StatusNet API documentstion](http://status.net/wiki/Twitter-compatible_API) and [Twitter API 1.0](https://dev.twitter.com/docs/api/1) while we are working on writing this section.

### account/verify_credentials
#### Unsupported parameters
* include_entities
* skip_status

### statuses/update
#### Parameter
* title: Title of the status
* status: Status in text format
* htmlstatus: Status in HTML format
* in_reply_to_status_id
* lat: latitude
* long: longitude
* media: image data

#### Unsupported parameters
* place_id
* display_coordinates
* trim_user
* include_entities

### statuses/update_with_media
#### Parameter
* title: Title of the status
* status: Status in text format
* htmlstatus: Status in HTML format
* in_reply_to_status_id
* lat: latitude
* long: longitude
* media: image data

#### Unsupported parameters
* place_id
* display_coordinates
* trim_user
* include_entities

### users/show
#### Parameter
* user_id: id of the user 
* screen_name: screen name (for technical reasons, this value is not unique!)

#### Unsupported parameters
* include_entities 

### statuses/home_timeline
#### Parameter
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### Unsupported parameters
* trim_user 
* include_rts 
* include_entities 
* contributor_details 

### statuses/friends_timeline
#### Parameter
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### Unsupported parameters
* trim_user 
* include_rts 
* include_entities 
* contributor_details 

### statuses/public_timeline
#### Parameter
* count: Items per page (default: 20)
* page: page number
* since_id: minimal id
* max_id: maximum id
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### Unsupported parameters
* trim_user 
* include_entities 

### statuses/show
#### Parameter
* id: message number
* conversation: if set to "1" show all messages of the conversation with the given id

#### Unsupported parameters
* trim_user 
* include_entities 
* include_my_retweet 

### statuses/retweet
#### Parameter
* id: message number

#### Unsupported parameters
* trim_user 
* include_entities 

### statuses/destroy
#### Parameter
* id: message number

#### Unsupported parameters
* trim_user 
* include_entities 

### statuses/mentions
#### Parameter
* count: Items per page (default: 20)
* since_id: minimal id
* max_id: maximum id
* page: page number

#### Unsupported parameters
* trim_user 
* include_rts 
* include_entities 
* contributor_details 

### statuses/replies
#### Parameter
* count: Items per page (default: 20)
* page: page number
* since_id: minimal id
* max_id: maximum id

#### Unsupported parameters
* trim_user 
* include_rts 
* include_entities 
* contributor_details 

### statuses/user_timeline
#### Parameter
* user_id
* screen_name
* since_id: minimal id
* count: Items per page (default: 20)
* max_id: maximum id
* page: page number
* exclude_replies: don't show replies (default: no)
* conversation_id: Shows all statuses of a given conversation.

#### Unsupported parameters
* trim_user 
* include_rts 
* include_entities 
* contributor_details 

### favorites
#### Parameters
* count: Items per page (default: 20)
* page: page number

#### Unsupported parameters
* user_id
* screen_name 
* since_id 
* max_id 
* include_entities

### account/rate_limit_status

### help/test

### statuses/friends
#### Unsupported parameters
* user_id 
* screen_name 
* cursor 
* include_entities 

### statuses/followers
#### Unsupported parameters
* user_id 
* screen_name 
* cursor 
* include_entities 

### statusnet/config

### statusnet/version

### friends/ids
#### Unsupported parameters
* user_id 
* screen_name 
* cursor 
* stringify_ids  

### followers/ids
#### Unsupported parameters
* user_id 
* screen_name 
* cursor 
* stringify_ids  

### direct_messages/new
#### Parameter
* user_id
* screen_name
* text
* replyto: ID of the replied direct message
* title: Title of the direct message

### direct_messages/conversation
Shows all direct messages of a conversation
#### Parameter
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"
* uri: URI of the conversation

### direct_messages/all
#### Parameter
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

### direct_messages/sent
#### Parameter
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

#### Unsupported parameters
* max_id 
* include_entities 

### direct_messages
#### Parameter
* count
* page 
* since_id 
* getText: Defines the format of the status field. Can be "html" or "plain"

#### Unsupported parameters
* max_id 
* include_entities 
* skip_status 

### oauth/request_token
#### Parameter
* oauth_callback 

#### Unsupported parameters
* x_auth_access_type 

### oauth/access_token
#### Parameter
* oauth_verifier 

#### Unsupported parameters
* x_auth_password 
* x_auth_username 
* x_auth_mode 

## Differences to the StatusNet and Twitter API
### General
#### Parameter
* include_entities: isn't working by now.


## Not Implemented API calls
The following list is extracted from the [API source file](https://github.com/friendica/friendica/blob/master/include/api.php) (at the very bottom):
* favorites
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