# How to make calls to the Database

The URL for the Node Machine is  "http://40.127.101.155/"

## Example Inputs and Outputs and their descriptions

| Call| Description | Input| Output|
| --- | --- | --- | --- |
|POST /db/login |Logs in the user. Returns true if the user matches a user in the database |username and password |If username and password matches something in the database, the user is returned and {loginSuccess : true}. If it does not match, it only returns {loginSuccess: false} |
|POST /db/register_user|Registers the user|username, password, age, sex = enum type "Male" or "Female" and email| {createSuccess: true} and {user information} or {createSuccess: false}|  
|POST /db/modify_user|Changes password, age, email and sex. Does not change usrname or usrid| username, password, age, sex = enum type "Male" or "Female" and email|{createSuccess: true} and {user information} or {createSuccess: false}|
|POST /db/get_platform_accounts| Gets all the account names of influencers stored in the database|platform (specifies which platform) = "twitter", "instagram" or "youtube" (it is an enum type; can only be these values)|"retrieveSucces" : true and all the names and their IDs, or "retrieveSuccess" : false if nothing is found (database has no platform accounts of that type) AND error.|
|POST /db/unfollow_influencer|Unfollows an influencer |influencer_id and user_id |{deleteSuccess: true} or {deleteSuccess: false}|
|POST /db/add_follow_influencer |Adds a follow to an influencer |influencer_id and user_id |{createSuccess: true} or {createSuccess: false} and {error specification} |
|POST /db/add_user_visit |Adds a user visit. Supposed to be used to collect statistics and log user visits |influencer_id and user_id and type_of_visit (can be 'profilevisit', 'instagrampost', 'twitterpost', 'youtubevideo') |{createSuccess: true} or {createSuccess: false} and {error specification}| 
|POST /db/get_follow_list_accounts |Returns a list of users that the user is following |user_id |{retrieveSucces : true and {all the influencers names, ids and their platform for each account} or if nothing is found (database has no platform accounts of that type {retrieveSuccess: false} and {error specification}|
|POST /db/insert_post |Inserts a post |real_name(real name of influencer, not null), nr_likes (not null), platform (not null), usr_text_content, date_posted, post_url, jsonContent. ALL must be specified. If you do not want to insert it, set "null" as input| {retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type {retrieveSuccess: false} ) and {error specification} |
|POST /db/get_content_from_infl |Returns posts from an influencer from a specific platform |platform (specifies which platform) = "twitter", "instagram" or "youtube" (it is an enum type; can only be these values), influencer_id( which influencer), top (optional, how many results we want) |{retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification}|
|POST /db/get_latest_posts |Returns the latest posts from the database (ordered by timestamp) |top (mandatory, specify number of results you want), user_id (specify which user you want to check if it is a follower, just send user logged in), platform = "instagram", "twitter" or "youtube" |{retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification}|
|POST /db/get_platf_accs_flwdinfls |Returns all the influencers with all their account info for each platform that a user follows. Stored in the database, not posts |user_id (mandatory, the id the user wants to retrieve the followed influencers for |{retrieveSuccess: true} and {all the info} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification} | 
|POST /db/create_tv_operator |Creates a tv operator |operatorname and password |{createSuccess: true} or {createSuccess: false} and {error specification}|
|POST /db/login_tv_operator |Login for a tv operator |operatorname and password |If correct {operatorId}, {name} and {hashedpwd} or if incorrect {loginSuccess: false}| 
|POST /db/change_tv_op_info |Change tv operator info |tv_op_id, operatorname (what it will become), password (what it will become)|{createSuccess: true} or {createSuccess: true}|
|GET /db/get_followed_infl_posts |Get all the posts from all the influencers that a user follows |userid (the userid that is following a specific set of users) |{retrieveSuccess: true} if fetch is successful and the posts (ordered by timestamp), false if not and an error message | 
|DELETE /db/delete_user |Delete a user based on usrid |usrid : id of the user to be deleted. password : password of the user (to confirm that the person deleting it, is actually the correct person) |returns the user that was deleted if the user was deleted, otherwise deleteSuccess = false |
|POST /db/search_influencer |Search for an influencer using keywords |keyword : what the user types in. Lower- or uppercase does not matter |Returns "influencerid", "influencername", "realname" and "imgurl". The imgurls are the ones linked to the influencers' platformaccounts stored in the database. If there is no imurl in any platformaccount, this will be empty, but if there is one, there will be one (enough that there exists for one)|
|GET /db/get_all_info_infl |Get all the info related to an influencer based on their id. Should be used when an influencer is clicked after searched |influencer_id : id of the influencer. post_platform (optional) : if you only want posts from a specific platform, specify "twitter", "youtube" or "instagram" |Returns all the columns from the influencer, all his platformaccounts as json and all his/hers posts in json format as well |
|/db/add_user_like |Adds a "like" to the post from the user |user_id and post_id |{createSuccess: true} or {createSuccess: false} and {error specification} |
|/db/delete_user_like|"Unlikes" a post that a user has liked |user_id and post_id |{deleteSuccess: true} or {deleteSuccess: false}|
|GET /db/get_for_autosearch|Returns the information needed for autofill when a user types in to search |user_id to be able to return if user is following or not|{retrieveSuccess: true} or {retrieveSuccess: false}, along with information about all influencers|
|GET /db/get_clicks_promoted_influencers|Returns the numberr of clicks/visits an influencer has, and if he or she is promoted by a campaign|promotion_id (optional) The column "ispromotedbycampaign" will be true for a specific influencer if the influencer is promoted by the promotion specified. tv_op_id (optional) : id of the tv operator that has promotion. The column "ispromotedbycampaign" will be true for a specific influencer if the influencer is promoted by a campaign that the tv operator has.|{retrieveSuccess: true} or {retrieveSuccess: false}, along with information about all influencers|
|POST /db/hashtag_promotion|Creates a promotion for a hashtag|promotion_type : can only be 'promotion' or 'demotion'. tag : name of the tag. If the tag does not exist nothing will be inserted. promotion_id : id of the promotion the tag promotion is related to.|{createSuccess: true} or {createSuccess: false} and {error specification}|
|POST /db/influencer_promotion|Creates a promotion for an influencer|promotion_type : can only be 'promotion' or 'demotion'. influencer_id : id of the influencer. promotion_id : id of the promotion the tag promotion is related to.|{createSuccess: true} or {createSuccess: false} and {error specification}|
|GET /db/get_most_followed_influencers|Get the most followed influencers|limit : specifies how many you want|A list of influencers ordered by the amount of followers|
|POST /db/add_ad_click|Insert an ad click, i.e., that a user has clicked an ad|user_id : id of user who clicked, ad_id : id of advertisement|insertionSuccess true or false and indication of how many rows were inserted|
|GET /db/get_avg_age_usrs_click|Get the average age of users who has clicked a specific post|ad_id : id of the specific ad|retrieveSuccess true or false and AVGAGE|
|GET /db/get_top_clicked_influencers|Returns the ten most clicked influencers in the database|(optional) limit : specifies how many you want|Returns a list with the ten most clicked influencers|
|GET /db/get_most_followed_users_clicked_promo|Returns the *limit* most followed influencers of all the users who has clicked on a specific advertisement post|limit : specifies how many influencers you want. ad_id : specifies the id of the specific tvoperator ad one wants statistics for|Returns a list with the amount defined in *limit*|
|GET /db/get_visits_over_time_for_ad|Returns the number of visits over time on a daily basis for a specific ad|ad_id : id of the specific ad to check visit history of|Returns the number of visits|
|POST /db/exclude_influencer|Excludes an influencer from the popular feed|influencerId|createSuccess true or false|
|POST /db/promote_post_popular|Promotes a post to the popular feed|postid|promoteSuccess true or false|
|GET /db/list_all_excluded_influencers|Lists all excluded influencers|-|retrieveSuccess true or false|
|POST /db/remove_promote_tag_post_popular|Makes a promoted in popular post not promoted in popular feed|postid|removePromoteSuccess true or false|
|POST /db/remove_promote_tag_post_following|Makes a promoted in followingr post not promoted in following feed|postid|removePromoteSuccess true or false|
|GET /db/list_all_promoted_posts|Lists all posts that are promoted|-|retrieveSuccess true or false|
|POST /db/promote_influencer|Makes a influencer promoted so that its posts are promoted|influencerId|createSuccess true or false|
|GET /db/list_all_promoted_influencers|Makes a promoted influencer not promoted|influencerId|retrieveSuccess true or false|
|POST /db/remove_excluded_or_promoted_influencer|Makes an influencer not promoted or excluded|influencerId|deleteSuccess true or false|



