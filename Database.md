# How to make calls to the Database

The URL for the Node Machine is  "http://40.127.101.155/"

## Example Inputs and Outputs and their descriptions

| Call| Description | Input| Output|
| --- | --- | --- | --- |
| /db/login |  Logs in the user. Returns true if the user matches a user in the database | username, password | If username and pwd matches something in the database, the user is returned together with "loginSuccess : true". If it does not match, it only returns {loginSuccess : false} |
| /db/register_user| Registers the user.| username, password, age, sex (true if male, false if female), email| "createSuccess" : true (and the user information) or false|  
| /db/modify_user| Changes password, age, email and sex. Does NOT change usrname or usrid. | username, password, age, sex (true if male, false if female), email| "createSuccess" : true (and the user information) or false |
| /db/get_platform_accounts| Gets all the accountnames of influencers, stored in the database| platform : specifies which platform. Can be: "twitter", "instagram" or "youtube" (it is an enum type; can only be these values)| "retrieveSucces" : true and all the names, or "retrieveSuccess" : false if nothing is found (database has no platform accounts of that type)|
