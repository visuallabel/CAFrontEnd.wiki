# Introduction

This page is contains use cases for the Content Analysis (CA) API interfaces. The purpose of the documentation is to illustrate the use of APIs needed to implement basic use cases required for content analysis ecosystem: uploading content; executing content analysis on the service back-ends; and retrieving content – or content metadata – based on search terms provided by a client (or user). In the scope of this documentation _content_ is limited to photographs (image-based content). The ecosystem is illustrated in the picture below, with related partner organization included.

![VisualLabel Ecosystem](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/D2I_M_Architecture-2538.png)





# Authentication

## Client Authentication

In the current implementation, the client authentication process uses the default front-end built-in authentication scheme (username + password) when needed. The supported authentication methods are:
* HTTP Basic Authentication.
* OAuth/OAuth2 using one of the supported 3rd party services (Google, Facebook, Twitter).
* Use of TLS/HTTPS if so desired.

All 3rd party storage solutions (e.g. Picasa, Facebook) are authenticated by the front-end for back-ends by using URL redirection.

## Back-end Authentication

In the current implementation the back-ends are assumed to be on trusted zone, and thus, are not authenticated in any other way than using a simple id check or IP-based authentication. The back-ends can be authenticated by utilizing one the methods available to clients if required.





# Use cases

The use cases are illustrated by sequence diagrams, and further explained by REST method calls and example responses. The uses cases omit user authentication, but assume that authentication has been performed when required by the methods used in the use cases.

## Content-Based Analysis

This use case is for scheduling analysis tasks on the analysis back-ends. The tasks are generated automatically when user connects an external photo account (e.g. Picasa), or when content of a previously connected account are synchronized with the front-end.

### Diagrams

![Content-based Analysis](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/sequences/sequence_content_based_analysis.png)

### Examples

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

**Retrieve photo (redirect) (Analysis Back-end -> Front-end): **

    Example Query:
    
    GET /rest/ca/r?uid=1&service_id=0
    
    Example Result:
    
    REDIRECT/PHOTO CONTENT

**taskFinished (Analysis Back-end -> Front-end): **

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

