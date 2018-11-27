## Youtube node machines and their descriptions

### getAccountInformation.js

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME @PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelName** |Pewdiepie| The user name of the channel | True|

### getChannelYoutube.js

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME @PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelID** |UC-lHJZR3Gqxm24_Vd_AJ5Yw| The channel ID | Either channelID or channelName needs to be true|
|**channelName** |Pewdiepie| The user name of the channel | Either channelID or channelName needs to be true|

### getChannelYoutubeVideos.js

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME @PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelID** |UC-lHJZR3Gqxm24_Vd_AJ5Yw| The channel ID | Either channelID or channelName needs to be true|
|**channelName** |Pewdiepie| The user name of the channel | Either channelID or channelName needs to be true|
|**count** |20|The maximum amount of videos you want. Is 5 as default and can max be 50 | False|