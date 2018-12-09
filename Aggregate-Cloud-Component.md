# How to get started with Aggregate Cloud component

The URL for the Node Machine is  "http://40.127.101.155/"

## In general there is six inputs for the requests:
* Asset type: what kind of content you want, e.g. tweet, video, picture, etc.
* Filter type: what kind of filter do you want to use to select your content, e.g. via username, geographic location, search, hashtag, etc.
* Filter value: the actual value of your filtration, e.g. “elonmusk”, “Sweden”, “swag” etc.
* Context: Is a special variable that exists to provide special context, e.g. if you are on a channel on youtube you might want to specify “current channel” as context, this way it will only provide content from the current channel. This hasn’t been implemented yet.
* Offset: Is a variable to specify where to begin, e.g. if you have the most trending list but want to load the next 30 trending content after seeing the first 30 trending the offset will be 30.
* Limit: Is a variable that specifies how much of a content you want, e.g. 10 tweets from every influencer or 30 tweets from a single one.

## There is currently 4 routes in the Cloud Component, these are:
* **/health**: exists just to check if you get a connection. Is a GET request.
* **/filters**: enables you to check what inputs are available for the filterType and assetType that you provide in the input. Is a GET request.
* **/content**: The function that actually gives you content by using the inputs that you have provided. This is a POST request. You can provide the following in the body of the request: assetType[], filterType[], filterValue, context, offset, limit. You only need to provide assetType and filterType, the rest are optional though filterValue is highly recommended. Where assetType and filterType are arrays of strings.
* **/search**: A function that currently is not available and does nothing. Is supposed to be some sort of advanced search according to Zenterio.

## Current version

POST  /content request(http://40.127.101.155/aggregate/content):
* **assetType** = [‘tweet’, 'youtube video', 'Instagram post', 'all']"
* **filterType** = [‘user’, 'influencer', 'popular', 'update', 'update platform accounts']
* **filterValue for user** = ['<[user id, TV operator id]>']
* **filterValue for influencer** = ['<[influencer id, user id]>']
* **filterValue for popular** = ['<[user id, TV operator id]>']
* **filterValue for update** = ['<'no input needed'>']
* **filterValue for update platform accounts** = ['<'no input needed'>']
* **Context** = “”, or can be whatever value you want, it wont do anything.
* **Offset** = ['<'insert your value here'>'], can also be left undefined
* **Limit** = ['<'insert your value here'>'], can be 1, 3, 5 or 10 etc. Specifies how many tweets you want from each influencer. 

# aggregate/content POST request with Postman
1. Create a Request.
2. Change to POST
3. Enter http://40.127.101.155/aggregate/content in the URL
4. Go to Body
5. Change to x-www-form-urlencoded
6. Enter following keys: filterType[0], assetType[0], filterValue, context, limit and offset.
7. filterType[0] should have value: user, assetType[0] should have value: tweet, Instagram post, youtube video or all
8. filterValue can either have value 'Popular' which gives the popular feed, any other value will make it search for a specific user.
9. Limit specifies how much of the content you want.
10. Offset and context does nothing at this point.

## Example request in NodeJS of aggregate/content POST request:
var request = require("request");

var options = { method: 'POST',\
  url: 'http://192.168.99.100/aggregate/content',\
  headers:\
   { 'Postman-Token': '02bb61bd-bf78-443f-83f7-2f2119d5c73d',\
     'cache-control': 'no-cache',\
     'Content-Type': 'application/x-www-form-urlencoded' },\
  form:\
   { 'filterType[0]': 'user id',\
     'assetType[0]': 'tweet',\
     filterValue: 1,\
     limit: '5' } };

request(options, function (error, response, body) {\
  if (error) throw new Error(error);

  console.log(body);\
});

## Output of aggregate/content POST request example:
[\
    {\
        "platform": "Twitter",\
        "user_id": 813286,\
        "user_url": "https://twitter.com/BarackObama",\
        "user_name": "Barack Obama",\
        "user_screen_name": "BarackObama",\
        "user_followers_count": 103258705,\
        "user_verified": true,\
        "user_profile_image_url": "http://pbs.twimg.com/profile_images/822547732376207360/5g0FC8XX.jpg",\
        "tweet_id": "1050564463907270656",\
        "tweet_text": "America is always at our best when we look out for each other. Please do what you can to help people recover and re... ",\
        "tweet_url": "https://twitter.com/BarackObama/status/1050564463907270656",\
        "tweet_favorite_count": 93044,\
        "tweet_retweet_count": 18185,\
        "tweet_created_at": "Fri Oct 12 01:51:01 +0000 2018",\
        "tweet_hashtags": ["LEMONADE"],\
        "tweet_media": ["http://pbs.twimg.com/media/Cgxa_INW4AAGBxz.jpg"]\
    }\
]

## Example Inputs and Outputs and their descriptions
### Important! Before POST requests can be made with /content, the database must be updated. This is done by setting filterType[0] to "update". 

| Call| Description | Input | Example output|
| --- | --- | --- | --- |
|GET /aggregate/| Index page| - | Hello! Welcome to Pumba! See the project Wiki for more information|
|GET /aggregate/health| Returns OK if you got connection | - | HTTP 200 OK code|
|GET /aggregate/filters?filterType=user&assetType=tweet| Returns the input available for the asset type and filter type specified | a assetType and a filterType |  [ "Popular","'<'enter your influencers username'>'"]|
|POST /aggregate/content | Returns content based on the input parameters specified | Look above. An example: assetType[0] = tweet, filterType[0] = popular, filterValue = 1, limit = 5 provides the 55 latest tweets | Array containing: platform, user_id, user_url, user_name, user_screen_name, user_followers_count, user_verified, user_profile_image_url, tweet_id, tweet_text, tweet_url, tweet_favourite_count, tweet_retweet_count, tweet_created_at, tweet_hashtags, tweet_media|
|GET /aggregate/search | Advanced search | - | For next release | 