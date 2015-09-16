# 1 Introduction

This page is contains use cases for the Content Analysis (CA) API interfaces. The purpose of the documentation is to illustrate the use of APIs needed to implement basic use cases required for content analysis ecosystem: uploading content; executing content analysis on the service back-ends; and retrieving content – or content metadata – based on search terms provided by a client (or user). In the scope of this documentation _content_ is limited to photographs (image-based content). The ecosystem is illustrated in the picture below, with related partner organization included.

![VisualLabel Ecosystem](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/D2I_M_Architecture-2538.png)





# 2 Authentication

## 2.1 Client Authentication

In the current implementation, the client authentication process uses the default front-end built-in authentication scheme (username + password) when needed. The supported authentication methods are:
* HTTP Basic Authentication.
* OAuth/OAuth2 using one of the supported 3rd party services (Google, Facebook, Twitter).
* Use of TLS/HTTPS if so desired.

All 3rd party storage solutions (e.g. Picasa, Facebook) are authenticated by the front-end for back-ends by using URL redirection.

## 2.2 Back-end Authentication

In the current implementation the back-ends are assumed to be on trusted zone, and thus, are not authenticated in any other way than using a simple id check or IP-based authentication. The back-ends can be authenticated by utilizing one the methods available to clients if required.





# 3 Use cases

The use cases are illustrated by sequence diagrams, and further explained by REST method calls and example responses. The uses cases omit user authentication, but assume that authentication has been performed when required by the methods used in the use cases.

## 3.1 Content-Based Analysis

This use case is for scheduling analysis tasks on the analysis back-ends. The tasks are generated automatically when user connects an external photo account (e.g. Picasa), or when content of a previously connected account are synchronized with the front-end.

### 3.1.1 Diagrams

![Content-based Analysis](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_content_based_analysis.png)

### 3.1.2 Examples

This example assumes that connecting an account has already been made by using the front-end. The connecting process is not explained as it is performed by the front-end’s internal functionality, and thus, it is out of scope of this documentation.

**addTask (Front-end -> Analysis Back-end):**

    Example Query:
    
    POST /rest/ca/addTask
    Content-Type: text/xml; charset=UTF-8
    
    [HTTP BODY STARTS]
    <?xml version="1.0" encoding="UTF-8"?>
    <taskDetails>
     <taskId>1</taskId>
     <taskType>ANALYSIS</taskType>
     <backendId>0</backendId>
     <userId>1</userId>
     <userConfidence>1</userConfidence>
     <callbackUri>http://fe.example.org/rest/ca/taskFinished</callbackUri>
     <mediaList>
      <media>
       <UID>1</UID>
       <serviceId>0</serviceId>
       <userId>1</userId>
       <url>http://fe.example.org/rest/ca/r?uid=1&amp;service_id=0</url>
       <credits>Creative Commons</credits>
       <name>Photo</name>
       <description>cute photo</description>
       <visibility>PRIVATE</visibility>
       <mediaType>PHOTO</mediaType>
       <objectList>
        <object>
         <objectId>123</objectId>
         <objectType>KEYWORD</objectType>
         <status>CANDIDATE</status>
         <backendId>0</backendId>
         <value>cute</value>
         <confidence>0.5</confidence>
         <rank>0</rank>
         <visualObjectId>1</visualObjectId>
         <mediaType>PHOTO</mediaType>
        </object>
       </objectList>
      </media>
     </mediaList>
    </taskDetails>
    [HTTP BODY ENDS]
    
    Example Result:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <response method="addTask" service="ca">
     <status>ok</status>
    </response>

**Retrieve photo (redirect) (Analysis Back-end -> Front-end):**

    Example Query:
    
    GET /rest/ca/r?uid=1&service_id=0
    
    Example Result:
    
    REDIRECT/PHOTO CONTENT

**taskFinished (Analysis Back-end -> Front-end):**

    Example Query:
    
    POST /rest/ca/taskFinished
    Content-Type: text/xml; charset=UTF-8
    
    [HTTP BODY STARTS]
    <?xml version="1.0" encoding="UTF-8"?>
    <taskResults>
     <taskId>1</taskId>
     <taskType>ANALYSIS</taskType>
     <backendId>0</backendId>
     <status>COMPLETED</status>
     <message>Analysis completed successfully.</message>
     <mediaList>
      <media>
       <UID>1</UID>
       <backendStatusList>
        <backendStatus>
         <backendId>0</backendId>
         <status>COMPLETED</status>
         <message>Completed successfully.</message>
        </backendStatus>
       </backendStatusList>
       <objectList>
        <object>
         <objectId>123</objectId>
         <objectType>KEYWORD</objectType>
         <status>CANDIDATE</status>
         <backendId>0</backendId>
         <value>cute</value>
         <confidence>0.5</confidence>
         <rank>0</rank>
         <mediaType>PHOTO</mediaType>
        </object>
       </objectList>
      </media>
     </mediaList>
    </taskResults>
    [HTTP BODY ENDS]
    
    Example Result:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <response method="taskFinished" service="ca">
     <status>ok</status>
    </response>




## 3.2 Content-Based Search

By using this method, the user can use a photo from external source to search similar photos from his/her photo collection, or from photos that other users have defined public.

## 3.2.1 Diagrams

![Content-Based Search](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_content_based_search.png)

## 3.2.2 Examples

**similarPhotosByContent (Client -> Front-end):**

    Example Query:
    
    POST /rest/ca/similarPhotosByContent?url=http%3A%2F%2Fexample.org%2Fimage.jpg&data_groups=all

**similarPhotosByContent (Request; Front-end -> Analysis Back-end):**

    Example Query:
    
    POST /rest/ca/similarPhotosByContent?url=http%3A%2F%2Fexample.org%2Fphoto.jpg&data_groups=all

**Retrieve photo (direct access from the given URL):**

    Example Query:

    GET /photo.jpg

    Example Result:

    PHOTO CONTENT

**Final Result (Response; Analysis Back-end -> Front-end):**

    Final Search Result:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <response method="similarPhotosByContent" service="ca">
     <status>ok</status>
     <mediaList>
      <media>
       <UID>1</UID>
     <objectList>
      <object>
       <objectId>123</objectId>
       <objectType>KEYWORD</objectType>
       <status>CANDIDATE</status>
       <backendId>0</backendId>
       <value>cute</value>
       <confidence>0.5</confidence>
       <rank>0</rank>
       <visualObjectId>1</visualObjectId>
       <mediaType>PHOTO</mediaType>
      </object>
     </objectList>
    </media>
   </mediaList>
  </response>

**Final Result (Front-end -> Client):**

    The results may include a combined result set received from multiple analysis back-ends. 
    In this example case only the results provided by a single back-end is shown.
    
    
    Final Search Result to Client:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <response method="similarPhotosByContent" service="ca">
     <status>ok</status>
     <mediaList>
      <media>
       <UID>1</UID>
       <objectList>
        <object>
         <objectId>123</objectId>
         <objectType>KEYWORD</objectType>
         <status>CANDIDATE</status>
         <backendId>0</backendId>
         <value>cute</value>
         <confidence>0.5</confidence>
         <rank>0</rank>
         <visualObjectId>1</visualObjectId>
         <mediaType>PHOTO</mediaType>
        </object>
       </objectList>
      </media>
     </mediaList>
    </response>

## 3.3 Facebook Profile Summarization

This use case is for scheduling summarization tasks on the analysis back-ends. The tasks are generated automatically when user connects an external account with profile content, or when content of a previously connected account are synchronized with the Front-end.

### 3.3.1 Diagrams

![Facebook Profile Summarization](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_text_summarization.png)

### 3.3.2 Examples

This example assumes that account connection has already been made using the Front-end. The connecting process is not explained as it is performed by The Front-end’s internal functionality, and thus, is out of scope of this documentation.

**addTask (Front-end -> Summarizer):**

    Example Query: 
     
    POST /rest/fbj/addTask 
    Content-Type: text/xml; charset=UTF-8 
     
    [HTTP BODY STARTS] 
    <?xml version="1.0" encoding="UTF-8"?> 
    <taskDetails> 
     <taskId>1</taskId> 
     <taskType>FACEBOOK_PROFILE_SUMMARIZATION</taskType> 
     <backendId>0</backendId> 
     <userId>1</userId> 
     <callbackUri>http://fe.example.org/rest/ca/taskFinished</callbackUri> 
     <profile> 
      <groupList> 
       <group> 
        <name weight=”5”>Super Secret Society of Super Secrecy</name> 
        <description weight=”3”>Waaaaay too secret for public description</description> 
        <owner>Pohtii Block</owner> 
        <updatedTimestamp>2013-04-24T15:20:13+0300</updatedTimestamp> 
        <groupPrivacy>SECRET</groupPrivacy> 
        <location> 
         <name>San Francisco, California</name> 
         <country>USA</country> 
         <state>California</state> 
         <city>San Francisco</city> 
        </location> 
       </group> 
      </groupList> 
      <likeList> 
       <like> 
        <category>Product/service</category> 
        <name>Facebook Developers</name> 
       </like> 
      </likeList> 
      <statusMessageList> 
       <statusMessage> 
        <commentList> 
         <comment> 
          <createdTimestamp>2013-04-11T16:02:21+0300</createdTimestamp> 
          <from>Pohtii Block</from> 
          <message weight=”1”>ooo, a real facebook developer :O</message> 
          <likeCount>0</likeCount> 
         </comment> 
        </commentList> 
        <from>Mary Peettersson</from> 
        <message weight=”2”>uuu... I am a real developer now!</message> 
        <updatedTimestamp>2013-04-11T12:02:21+0300</updatedTimestamp> 
        <likeCount>0</likeCount> 
       </statusMessage> 
      </statusMessageList> 
      <photoDescriptionList> 
       <photoDescription> 
        <photoUID>0</photoUID> 
        <commentList> 
         <comment> 
          <createdTimestamp>2013-05-07T17:36:12+0300</createdTimestamp> 
          <from>Mary Peettersson</from> 
          <likeCount>1</likeCount> 
          <message weight=1”>testing facebook comments</message> 
         </comment> 
        </commentList> 
        <createdTimestamp>2013-04-11T16:07:28+0300</createdTimestamp> 
        <description weight=2”>Except for this picture, which also has Mona Lisa.</description> 
        <from>Mary Peettersson</from> 
        <likeCount>0</likeCount> 
        <location> 
        <city>Paris</city> 
         <country>France</country> 
         <name>Musée du Louvre</name> 
        </location> 
        <updatedTimestamp>2013-05-07T17:04:21+0300</updatedTimestamp> 
        <photoTagList> 
         <photoTag> 
          <value>Museum</value> 
         </photoTag> 
        </photoTagList> 
       </photoDescription> 
      </photoDescriptionList> 
      <videoDescriptionList> 
       <videoDescription> 
        <createdTimestamp>2013-04-11T16:07:28+0300</createdTimestamp> 
        <description weight=”2”>An example of a video description.</description> 
        <from>Mary Peettersson</from> 
        <updatedTimestamp>2013-05-07T17:04:21+0300</updatedTimestamp> 
       </videoDescription> 
      </videoDescriptionList> 
      <eventList> 
       <event> 
        <RSVPStatus>ATTENDING</RSVPStatus> 
        <location> 
         <name>The Moon</name> 
        </location> 
        <owner>Pohtii Block</owner> <!-- owner of this event --> 
        <description weight=”3”>The coolest party on this wo... outside this world</description> 
        <name weight=”5”>Väärä's BDay Party</name> 
        <startTimestamp>2013-06-08T00:00:00+0300</startTimestamp> 
        <endTimestamp>2013-06-09T00:05:00+0300</endTimestamp> 
        <updatedTimestamp>2013-05-07T00:05:00+0300</updatedTimestamp> 
        <groupPrivacy>SECRET</groupPrivacy> 
       </event> 
      </eventList> 
      <userDetails> 
       <bio>I'm a fun loving girl. I like sports, camping and kids. Here ends the 
    first chapter of my bio. Here begins the next chapter of my bio. Just typing 
    here some stuff about me. Pretty cool, eh?</bio> 
       <birthday>1992-02-07T00:00:00+0200</birthday> 
       <gender>FEMALE</gender> 
       <hometown>Jakarta, Indonesia</hometown> 
       <location> 
        <name>London, United Kingdom</name> 
       </location> 
       <name>Peettersson, Mary</name> 
       <political>Republican Party</political> 
       <relationshipList> 
        <relationship> 
         <relationshipType>Married</relationshipType> 
         <with>Peter Peettersson</with> 
        </relationship> 
       </relationshipList> 
       <religion>Catholic</religion> 
       <updatedTimestamp>2013-05-07T17:04:21+0300</updatedTimestamp> 
       <userId>3</userId> <!-- Front-end UserId for this FB User --> 
       <facebookId>0</facebookId> 
      </userDetails>
     </profile> 
    </taskDetails> 
    [HTTP BODY ENDS] 
     
    Example Result: 
     
    <?xml version="1.0" encoding="UTF-8"?> 
    <response method="addTask" service="fbj"> 
     <status>ok</status> 
    </response>

**taskFinished (Summarizer -> Front-end):**

    Example Query: 
     
    POST /rest/fbj/taskFinished 
    Content-Type: text/xml; charset=UTF-8 
     
    [HTTP BODY STARTS] 
    <?xml version="1.0" encoding="UTF-8"?> 
    <taskResults> 
     <taskId>1</taskId> 
     <taskType>FACEBOOK_PROFILE_SUMMARIZATION</taskType> 
     <backendId>0</backendId> 
     <status>COMPLETED</status> 
     <message>Summarization completed successfully.</message> 
     <objectList> 
      <object> 
       <objectId>123</objectId> 
       <objectType>KEYWORD</objectType> 
       <status>CANDIDATE</status> 
       <backendId>0</backendId> 
       <value>cute</value> 
       <confidence>9.8058747237</confidence> 
       <rank>0</rank> 
      </object> 
     </objectList> 
     <mediaList> 
      <media> 
       <UID>0</UID> 
       <objectList> 
        <object> 
         <objectId>124</objectId> 
         <objectType>KEYWORD</objectType> 
         <status>CANDIDATE</status> 
         <backendId>0</backendId> 
         <value>biking</value> 
         <confidence>4.58747237</confidence> 
         <rank>0</rank> 
         <mediaType>PHOTO</mediaType> 
        </object> 
       </objectList> 
      </media> 
     </mediaList> 
    </taskResults> 
    [HTTP BODY ENDS]
    
    Example Result: 
     
    <?xml version="1.0" encoding="UTF-8"?> 
    <response method="taskFinished" service="fbj"> 
     <status>ok</status> 
    </response>

## 3.4 Facebook Profile Summarization Feedback

This use case is for scheduling summarization feedback tasks on the analysis back-
ends. The tasks are generated automatically when gives feedback (i.e. ranks the 
tags) on the previously generated tags.

### 3.4.1 Diagrams

![Facebook Summarization Feedback](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_text_summarization_feedback.png)

### 3.4.2 Examples

**setRank (Client -> Front-end):**

    Example Query: 
     
    POST /rest/fbj/setRank?rank=1:100,2:-10 
     
    Example Result: 
     
    <?xml version="1.0" encoding="UTF-8"?> 
    <response service="fbj" method="setRank"> 
     <status>ok</status> 
    </response> 

**addTask (Front-End -> Summarizer):**

    Example Query: 
     
    POST /rest/fbj/addTask 
    Content-Type: text/xml; charset=UTF-8 
     
    [HTTP BODY STARTS] 
    <?xml version="1.0" encoding="UTF-8"?> 
    <taskDetails> 
     <taskId>1</taskId> 
     <taskType>FACEBOOK_PROFILE_SUMMARIZATION</taskType> 
     <backendId>0</backendId> 
     <userId>1</userId> 
     <callbackUri>http://fe.example.org/rest/ca/taskFinished</callbackUri> 
     <objectList> 
      <object> 
       <objectId>123</objectId> 
       <objectType>KEYWORD</objectType> 
       <status>CANDIDATE</status> 
       <backendId>0</backendId> 
       <value>cute</value> 
       <confidence>9.8058747237</confidence> 
       <rank>0</rank> 
       <visualObjectId>1</visualObjectId> 
      </object> 
     </objectList> 
    </taskDetails> 
    [HTTP BODY ENDS] 
     
    Example Result: 
     
    <?xml version="1.0" encoding="UTF-8"?> 
    <response method="addTask" service="fbj"> 
     <status>ok</status> 
    </response>

Note that the Facebook Summarization Feedback tasks may not produce any results, 
and thus, no further communication is needed. Responding with  taskFinished is not 
required. Responding with a proper status code without results is accepted and will 
simply update the analysis status on the front-end. 

## 3.5 File Upload and Analysis

This use case is for uploading a file to the service and starting a photo analysis task 
for the file. The example assumes that the uploaded file is an image file of a 
supported format. This example use case utilizes the default back-ends provided by 
the system, and omits the parts of the process involving back-ends for simplification.

### 3.5.1 Diagrams

![File Upload and Analysis](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_file_upload_analyze.png)

### 3.5.2 Examples

This example omits the analysis task creation and delivery to the analysis back-ends. 
 
**addFile (Client -> Front-end):**

    Example Query: 
     
    POST /rest/fs/addFile 
     
    [HTTP BODY STARTS] 
     
    [File Contents] 
     
    [HTTP BODY ENDS] 
     
    Example Result: 
     
    <?xml version="1.0" encoding="UTF-8"?> 
    <response method="addFile" service="fs"> 
     <fileList> 
      <file> 
       <fileId>0</fileId> 
       <url>http://fe.example.org/00000000-abcd-efgh-ijkl-000000000000.jpg</url> 
      </file> 
     </fileList> 
     <status>ok</status> 
    </response>

**Add received URL to analysis (Client -> Front-end):**

    Example Query:
    
    POST /rest/cos/addUrl?url=http%3A%2F%2Ffe.example.org%2F00000000-abcd-efgh-ijkl-000000000000.jpg
    
    Example Result:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <response method="addUrl" service="cos">
     <status>ok</status>
    </response>

