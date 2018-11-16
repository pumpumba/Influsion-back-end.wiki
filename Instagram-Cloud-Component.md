## Example Inputs and Outputs and their descriptions

| Call| Description |Input | Output|
| --- | --- | --- | --- |

| /instagram/health|Returns a welcome message if ok| None |Hello! Welcome to Pumba! For Instagram API alternative, go to ./api/instagram|

| /instagram/filters?filterType=user&assetType=tweet| Returns the input available for the asset type and filter type specified |assetType(string), filterType(string) | [ "Popular","'<'enter your influencers username'>'"]|

| /api/twitter?request_type=popular | Returns the popular feed | - |Array containing: platform, user_id, user_url, user_name, user_screen_name, user_followers_count, user_verified, user_profile_image_url, tweet_id, tweet_text, tweet_url, tweet_favourite_count, tweet_retweet_count, tweet_created_at, tweet_hashtags, tweet_media|

| /twitter/search | Advanced search | - | For next release | 