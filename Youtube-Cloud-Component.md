## Example Inputs and Outputs and their descriptions

| Call| Description |Input | Output|
| --- | --- | --- | --- |
|GET /youtube/ |Index page| - |Welcome to Pumba|
|GET /youtube/health|Exists to see if the page is live| - |HTTP response 200 code OK|
|GET /youtube/filters?filterType=user&assetType=youtube video| Returns the input available for the asset type and filter type specified |assetType(string), filterType(string) | [ "Popular","'<'enter your influencers username'>'"]|
| POST /youtube/content | Returns content based on the input parameters specified | Check "Aggregate Cloud Component"-page. Example: assetType[0]= youtube video, filterType[0]= influencer, filterValue = pewdiepie, limit = 3 will return Pewdiepie's 3 latests videos |Array containing: platform", channel_id, channel_url, channel_title, video_id, video_url, video_embeded_url, video_title, video_description, video_created_at, video_thumbnail_url, video_view_count, video_like_count, video_dislike_count, video_comment_count|
|GET /youtube/search | Currently not available | - | - | 
