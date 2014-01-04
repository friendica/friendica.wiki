The friendica API aims to be compatible to the [StatusNet API](http://status.net/wiki/Twitter-compatible_API) which aims to be compatible to the [Twitter API 1.0](https://dev.twitter.com/docs). That said, please refer to the linked documents if you need more information than what is listed here.

## Implemented API calls

_tbd_... please refer to the [StatusNet API documentstion](http://status.net/wiki/Twitter-compatible_API) and [Twitter API 1.0](https://dev.twitter.com/docs/api/1) while we work on writing this section up.

## Differences to the StatusNet and Twitter API

#### Paraneter
* include_entities: isn't working by now.
* getText: Defines the format of the status field. Can be "html" or "plain"

### statuses/home_timeline
#### Paraneter
* conversation_id: Shows all statuses of a given conversation.

### direct_messages
#### Paraneter
* getText: Defines the format of the status field. Can be "html" or "plain"

### direct_messages/all
#### Paraneter
* getText: Defines the format of the status field. Can be "html" or "plain"

### direct_messages/sent
#### Paraneter
* getText: Defines the format of the status field. Can be "html" or "plain"

### direct_messages/conversation
Shows all direct messages of a conversation
#### Paraneter
* getText: Defines the format of the status field. Can be "html" or "plain"
* uri: URI of the conversation

### direct_messages/new
#### Paraneter
* replyto: ID of the replied direct message
* title: Title of the direct message

### statuses/update
#### Parameter
* title: Title of the status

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