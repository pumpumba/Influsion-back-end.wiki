## Example Inputs and Outputs and their descriptions

| Call| Description |Input | Output|
| --- | --- | --- | --- |
|GET /youtube/ |Index page| - |Welcome to Pumba|
|GET /youtube/health|Exists to see if the page is live| - |HTTP response 200 code OK|
|GET /youtube/filters?filterType=user&assetType=youtube video| Returns the input available for the asset type and filter type specified |assetType(string), filterType(string) | [ "Popular","'<'enter your influencers username'>'"]|
| POST /youtube/content | Returns content based on the input parameters specified | Check "Aggregate Cloud Component"-page. Example: assetType[0]= youtube video, filterType[0]= influencer, filterValue = pewdiepie, limit = 3 will return Pewdiepie's 3 latests videos |Array containing: platform, user_id, user_url, user_name, user_screen_name, user_followers_count, user_verified, user_profile_image_url, tweet_id, tweet_text, tweet_url, tweet_favourite_count, tweet_retweet_count, tweet_created_at, tweet_hashtags, tweet_media|
|GET /youtube/search | Currently not available | - | - | 