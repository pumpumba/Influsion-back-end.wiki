# How to make calls to the Database

The URL for the Node Machine is  "http://40.127.101.155/"

## Example Inputs and Outputs and their descriptions

| Call| Description | Input| Output|Example output|
| --- | --- | --- | --- | --- |
| /db/login |  Logs in the user. Returns true if the user matches a user in the database | username, password | If username and pwd matches something in the database, the user is returned together with "loginSuccess : true". If it does not match, it only returns {loginSuccess : false} |
| /twitter/health| Returns OK if you got connection| HTTP 200 OK code|
