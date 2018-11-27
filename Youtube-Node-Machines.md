# Youtube node machines and their descriptions

## getAccountInformation.js

Get content from Youtube by providing Google email, Google private key, and a channel ID or channel name.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME@ PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelName** |Pewdiepie| The user name of the channel | True|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|

## getChannelYoutube.js

Get content from Youtube by providing Google email, Google private key, and a channel ID or channel name.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME@ PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelID** |UC-lHJZR3Gqxm24_Vd_AJ5Yw| The channel ID | Either channelID or channelName needs to be true|
|**channelName** |Pewdiepie| The user name of the channel | Either channelID or channelName needs to be true|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|

## getChannelYoutubeVideos.js

Get content from Youtube by providing Google email, Google private key, a channel ID or channel name, and a count of results.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**googleEmail** |SERVICE_ACCOUNT_NAME@ PROJECT_ID.iam.gserviceaccount.com| The required google private service account email | True|
|**googlePrivateKey** |vNIXE0xscrmjlyV-12Nj_BvUPaw=| The required google private service account key | True|
|**channelID** |UC-lHJZR3Gqxm24_Vd_AJ5Yw| The channel ID | Either channelID or channelName needs to be true|
|**channelName** |Pewdiepie| The user name of the channel | Either channelID or channelName needs to be true|
|**count** |20|The maximum amount of videos you want. Is 5 as default and can max be 50 | False|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns youtube videos from channel|