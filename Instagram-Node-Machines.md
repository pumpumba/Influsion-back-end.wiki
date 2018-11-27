# Instagram node machines and their descriptions

## getAccountInformation.js

Get content from Instagram by providing API access token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**accessToken** |djfh48HUIiuUd73y3hhuIsadsagdui7676aksdjfidsojfi KSHFOUSDHFk3k3k3wr23ujdkafhsdjhfjsdhkjfhdskj JKAHSD728237JKJSHFDSFKJSHDJKFHKJDSHJjh dsfoiushfhsdoifhoiuesdoir4isjofois| Your Instagram access API token | True|
|**accessId** | 73264732487234723 | Your Instagram business account ID| True|
|**screenName** |katyperry|The Instagram username of the person you want posts from | True|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns information about instagram account|

## getInstaPosts.js

Get content from Instagram by providing API access token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**accessToken** |djfh48HUIiuUd73y3hhuIsadsagdui7676aksdjfidsojfi KSHFOUSDHFk3k3k3wr23ujdkafhsdjhfjsdhkjfhdskj JKAHSD728237JKJSHFDSFKJSHDJKFHKJDSHJjh dsfoiushfhsdoifhoiuesdoir4isjofois| Your Instagram access API token | True|
|**accessId** | 73264732487234723 | Your Instagram business account ID| True|
|**screenName** |katyperry|The Instagram username of the person you want posts from | True|
|**postCount** |20|The maximum amount of posts you want | True|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns posts from User|

## getPopularInstaPosts.js

Get content from Instagram by providing API access token, asset type, filter type, filter value and context.

### Calls

| Input| Example| Description |Required |
| --- | --- | --- |--- |
|**accessToken** |djfh48HUIiuUd73y3hhuIsadsagdui7676aksdjfidsojfi KSHFOUSDHFk3k3k3wr23ujdkafhsdjhfjsdhkjfhdskj JKAHSD728237JKJSHFDSFKJSHDJKFHKJDSHJjh dsfoiushfhsdoifhoiuesdoir4isjofois| Your Instagram access API token | True|
|**accessId** | 73264732487234723 | Your Instagram business account ID| True|
|**screenName** |katyperry|The Instagram username of the person you want posts from | True|
|**postCount** |20|The maximum amount of posts you want | True|

### Possible outputs

| Output| Description |
| --- | --- | 
|**error** |Unexpected error occurred|
|**wrongOrNoKey** |Invalid or unprovided API key. All calls must have a key|
|**success** |Returns posts from User|