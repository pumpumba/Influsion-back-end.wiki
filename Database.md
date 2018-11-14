# How to make calls to the Database

The URL for the Node Machine is  "http://40.127.101.155/"

## Example Inputs and Outputs and their descriptions

| Call| Description | Input| Output|
| --- | --- | --- | --- |
|/db/login |Logs in the user. Returns true if the user matches a user in the database |username and password |If username and password matches something in the database, the user is returned and {loginSuccess : true}. If it does not match, it only returns {loginSuccess: false} |
|/db/register_user|Registers the user|username, password, age, sex = "true"(male) or "false"(female) and email| {createSuccess: true} and {user information} or {createSuccess: false}|  
|/db/modify_user|Changes password, age, email and sex. Does not change usrname or usrid| username, password, age, sex="true"(male) or "false"(female) and email|{createSuccess: true} and {user information} or {createSuccess: false}|
|/db/get_platform_accounts| Gets all the account names of influencers stored in the database|platform (specifies which platform) = "twitter", "instagram" or "youtube" (it is an enum type; can only be these values)| {retrieveSucces: true} and {all the names of the influencers} or {retrieveSuccess: false} if nothing is found (database has no platform accounts of that type)|
|/db/unfollow_influencer|Unfollows an influencer |influencer_id and user_id |{deleteSuccess: true} or {deleteSuccess: false}|
|/db/add_follow_influencer |Adds a follow to an influencer |influencer_id and user_id |{createSuccess: true} or {createSuccess: false} and {error specification} |
|/db/add_user_visit |Adds a user visit. Supposed to be used to collect statistics and log user visits |influencer_id and user_id |{createSuccess: true} or {createSuccess: false} {error specification}| 
|/db/get_follow_list_accounts |Returns a list of users that the user is following |user_id |{retrieveSucces : true and {all the influencers names, ids and their platform for each account} or if nothing is found (database has no platform accounts of that type {retrieveSuccess: false} and {error specification}|
|/db/insert_post |Inserts a post |real_name(real name of influencer, not null), nr_likes (not null), platform (not null), usr_text_content, date_posted, post_url, jsonContent. ALL must be specified. If you do not want to insert it, set "null" as input| {retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type {retrieveSuccess: false} ) and {error specification} |
|/db/get_content_from_infl |Returns posts from an influencer from a specific platform |platform (specifies which platform) = "twitter", "instagram" or "youtube" (it is an enum type; can only be these values), influencer_id( which influencer), top (optional, how many results we want) |{retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification}|
|/db/get_latest_posts |Returns the latest posts from the database (ordered by timestamp) |top (mandatory, specify number of results you want), user_id (specify which user you want to check if it is a follower, just send user logged in), platform = "instagram", "twitter" or "youtube" |{retrieveSucces: true} and {all the names} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification}|
|/db/get_platf_accs_flwdinfls |Returns all the influencers with all their account info for each platform that a user follows. Stored in the database, not posts |user_id (mandatory, the id the user wants to retrieve the followed influencers for |{retrieveSuccess: true} and {all the info} or if nothing is found (database has no platform accounts of that type) {retrieveSuccess: false} and {error specification} | 
|/db/create_tv_operator |Creates a tv operator |operatorname and password |{createSuccess: true} or {createSuccess: false} and {error specification}|
|/db/login_tv_operator |Login for a tv operator |operatorname and password |If correct {operatorId}, {name} and {hashedpwd} or if incorrect {loginSuccess: false}| 
|/db/change_tv_op_info |Change tv operator info |tv_op_id, operatorname (what it will become), password (what it will become)|{createSuccess: true} or {createSuccess: true}|
|/db/get_followed_infl_posts |Get all the posts from all the influencers that a user follows |userid (the userid that is following a specific set of users) |{retrieveSuccess: true} if fetch is successful and the posts (ordered by timestamp), false if not and an error message | 
|/db/delete_user |Delete a user based on usrid | usrid : id of the user to be deleted. password : password of the user (to confirm that the person deleting it, is actually the correct person) | returns the user that was deleted if the user was deleted, otherwise deleteSuccess = false |
|/db/search_influencer |Search for an influencer using keywords | keyword : what the user types in. Lower- or uppercase does not matter |Returns "influencerid", "influencername", "realname" and "imgurl". The imgurls are the ones linked to the influencers' platformaccounts stored in the database. If there is no imurl in any platformaccount, this will be empty, but if there is one, there will be one (enough that there exists for one)|
|/db/get_all_info_infl |Get all the info related to an influencer based on their id. Should be used when an influencer is clicked after searched |influencer_id : id of the influencer. post_platform (optional) : if you only want posts from a specific platform, specify "twitter", "youtube" or "instagram" |Returns all the columns from the influencer, all his platformaccounts as json and all his/hers posts in json format as well |
|/db/login2 |Logs in the user. Returns true if the user matches a user in the database |username and password |If username and password matches something in the database, the user is returned and {loginSuccess : true}. If it does not match, it only returns {loginSuccess: false} |

| /db/add_user_like | Adds a "like" to the post from the user | user_id and post_id | createSuccess = true or false  with error specification if false |

| d| a|w |x |

|/db/login2 |Logs in the user. Returns true if the user matches a user in the database |username and password |If username and password matches something in the database, the user is returned and {loginSuccess : true}. If it does not match, it only returns {loginSuccess: false} |