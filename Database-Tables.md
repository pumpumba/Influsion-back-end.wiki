The database is an organized collection of data and contains tables. How the database is structured is presented below. 

Three different enum types are used and contains a static ordered set of values as followed: 
1. PF = instagram, twitter or youtube. 
2. PROMOTIONDEMOTION = promotion or demotion
3. SEXX = Male or Female
4. VISITTYPE = profilevisit, instagrampost, twitterpost or youtubevideo

In the database, the following tables could be found. 

|Table|Description| Columns i the table|
| --- | --- | --- |
|USR|Containing info about the user| * USRID - Primary key <br> * USRNAME - Varchar max 20, not null, unique <br> * HASHEDPWD - varchar, not null <br> * EMAIL - varchar, unique <br> * AGE - int <br> * SEX - SEXX|
|LOCATION|??| * LOCATIONID - Primary key <br> * LOCATIONNAME - Varchar, not null <br> * LOCATIONTYPE - varchar, not null <br> * REGIONID - ?? <br> * COUNTRYID - ??|
|INFLUENCER|??| * INFLUENCERID - Primary key <br> * INFLUENCERNAME - Varchar, not null, unique <br> * REALNAME - varchar<br> * AGE - int <br> * SEX - SEXX <br> * PICLINK - text <br> * REGIONID - ?? <br> * COUNTRYID - ??|
|USRFLWINFL|??| * RELATIONID - Primary key <br> * FLWRID - Reference to USR, not null <br> * INFLID - Reference to INFLUENCER, not null <br> * Constraint - only one follow can exists|
|USRVISIT|A visit to a profile| * RELATIONID - Primary key <br> * USRID - Reference to USR, not null <br> * INFLID - Reference to INFLUENCER, not null <br> * VISITIME - Timestampz (Default: now), not null <br> * TYPEOFVISIT - VISITTYPE, not null|
|POST|Posts from the different platforms| * POSTID - Primary key <br> * INFLID - Reference to INFLUENCER, not null <br> * NRLIKES - int, not null <br> * PLATFORM - PF, not null <br> * USRTXTCONTENT - text <br> * POSTED - Timestampz <br> * POSTPLATFORMID - integer <br> * POSTURL - varchar, unique <br> * PLATFORMCONTENT - JSON <br> * Constraint - Store only one of each post|
|USRLIKEPOST| Enable a user to like a specific post from an inluencer| * USRLIKE - Primary key <br> * POSTID - Reference to POST<br> * USRID - Reference to USR <br> * Constraint - Only one like per post per user|
|TAG|??| * TAGID - Primary key <br> * TAGNAME - Varchar, unique <br>|
|PLATFORMACCOUNT|The information of an account of an influencer on a specific platform| * INFLID - Reference to INFLUENCER, not null <br> * ACTNAME - Varchar, not null <br> * PLATFORM - PF, not null <br> * NRFLWRS - int <br> * MEMBERSINCE - Date <br> * ACTURL - Text <br> * IMGURL - Text <br> * VERIFIED - Boolean <br> * USERDESC - Text <br> * PLATFORMCONTENT - JSON <br> * Constraint - ??|
|TVOPERATOR|??| * TVOPERATORID - Primary key <br> * TVOPERATORNAME - Varchar, not null, unique <br> * HASHEDPWD - varchar, not null|
|TVOPERATORCONTENT|??| * ADID - Primary key <br> * TITLE - Varchar, not null <br> * TVOPERATORID - Reference to TVOPERATOR, not null <br> * IMGURL - Varchar <br> * TEXTDESCRIPTION - Varchar|
|PROMOTION|A promotion that can be created by a tv operator| * PROMOTIONID - Primary key <br> * PROMOTIONNAME - Varchar, not null <br> * TVOPERATORID - Reference to TVOPERATOR, not null <br> * STARTDATE - Timestamptz <br> * ENDDATE - Timestamtz|
|TAGFORINFLUENCER|??| * TAGID - Reference to TAG <br> * INFLID - Reference to INFLUENCER|
 