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

