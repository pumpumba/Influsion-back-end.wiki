## Example Inputs and Outputs and their descriptions

| Call| Description |Input | Output|
| --- | --- | --- | --- |
| /instagram/health|Returns a welcome message if ok| None |Hello! Welcome to Pumba! For Instagram API alternative, go to ./api/instagram|
| /instagram/filters?filterType=user&assetType=tweet| Returns the input available for the asset type and filter type specified |assetType(string), filterType(string) | [ "Popular","'<'enter your influencers username'>'"]|
| POST /instagram?request_type=popular | Returns the popular feed | assetType[](string[]), filterType[](string[]), filterValue, context, offset(int), limit(int)  |Array containing: platform, userId, userUrl, userName, userScreenName, userFollowersCount, userProfileImageUrl, postLikeCount, postId, postUrl, postText, postCreatedAt, postMedia, postHashtags|
| /instagram/search | Advanced search | - | - | 