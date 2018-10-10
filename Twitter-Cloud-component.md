# How to get started with Twitter Cloud component


| Call| Description | Example output|
| --- | --- | --- |
| /twitter/health| Returns OK if you got connection| HTTP 200 OK code|
| //twitter/filters?filerType=user&assetType=tweet| Returns the input available for the asset type and filter type specified |  [ "Popular","<enter your influencers username> "]|
| /api/twitter?request_type=popular | Returns the popular feed | Array containing: platform, user_id; user_url, user_name, user_screen_name, user_followers_count, user_verified, user_profile_image_url, tweet_text, tweet_url, tweet_favourite_count, tweet_retweet_count, retweet_count, tweet_create_at, hashtags, media|
| /twitter/search | Advanced search | For next release | 