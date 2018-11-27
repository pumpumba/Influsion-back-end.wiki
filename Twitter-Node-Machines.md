# Twitter node machines and their descriptions

## getAccountInformation.js

Get content from Twitter by providing API bearer token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**consumerKey** |ODUfdisauPUdufsoUSF| Your Twitter consumer API key | Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**consumerSecret** |ODUfdisauPUdufsoUSF| Your Twitter consumer API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessToken** |ODUfdisauPUdufsoUSF| Your Twitter access API token| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessSecret** |ODUfdisauPUdufsoUSF| Your Twitter access API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**bearerToken** |ODUfdisauPUdufsoUSF| Your Twitter Bearertoken API key| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**userScreenName** |elonmusk| The Twitter user screen name of person you want tweets from| True|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|


## getPopularTweets.js

Get content from Twitter by providing API bearer token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**consumerKey** |ODUfdisauPUdufsoUSF| Your Twitter consumer API key | Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**consumerSecret** |ODUfdisauPUdufsoUSF| Your Twitter consumer API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessToken** |ODUfdisauPUdufsoUSF| Your Twitter access API token| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessSecret** |ODUfdisauPUdufsoUSF| Your Twitter access API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**bearerToken** |ODUfdisauPUdufsoUSF| Your Twitter Bearertoken API key| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**userScreenName** |elonmusk| The Twitter user screen name of person you want tweets from| True|
|**count** |20| The amount of recent tweets to be pulled from each influencer, these will then be sorted| False|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|


## getUserTweets.js

Get content from Twitter by providing API bearer token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**consumerKey** |ODUfdisauPUdufsoUSF| Your Twitter consumer API key | Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**consumerSecret** |ODUfdisauPUdufsoUSF| Your Twitter consumer API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessToken** |ODUfdisauPUdufsoUSF| Your Twitter access API token| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**accessSecret** |ODUfdisauPUdufsoUSF| Your Twitter access API secret| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**bearerToken** |ODUfdisauPUdufsoUSF| Your Twitter Bearertoken API key| Either "bearerToken" or **ALL** of "consumerKey", "consumerSecret", accessToken **AND** accessSecret is required|
|**userScreenName** |elonmusk| The Twitter user screen name of person you want tweets from| True|
|**count** |20| The amount of recent tweets to be pulled from each influencer, these will then be sorted| False|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|

