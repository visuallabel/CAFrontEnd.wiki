Welcome to the VisualLabel front-end wiki page! The wiki contains useful information about the VisualLabel service.

# Table of Contents  
[1 Introduction](#1-introduction)  
[2 Front-end](#2-front-end)  
[3 Back-ends](#3-back-ends)  
&nbsp;&nbsp;[3.1 MUVIS](#31-muvis)  
&nbsp;&nbsp;[3.1 PicSOM](#32-picsom)  
&nbsp;&nbsp;[3.1 Summarizer](#33-summarizer)  

# 1 Introduction

VisualLabel is a content analysis framework designed in the [Data to Intelligence](http://www.datatointelligence.fi) program. The participants of the multimedia ecosystem - that is, those responsible for the design, development and implementation of the framework - are shown in the Figure below. The Figure also illustrates the overall structure of the framework.

![VisualLabel Ecosystem](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/D2I_M_Architecture-2538.png)

The main goal of the framework is to provide the user meaningful information (metadata) of his/hers multimedia content - in this case, images, videos and social media profiles. This metadata can be used to classify the user's content, and it can be used in advanced search queries. The actual multimedia content can be located on any of the supported content provider services (Facebook, Picasa, Twitter). The user can synchronize the content with the VisualLabel service by connecting his/hers account with the service. Upon synchronization the metadata for the account contents are retrieved and based on this data analysis tasks are created and delivered to analysis back-ends. For images and videos the tasks generally contain basic details of the images (URLs, EXIF-data, etc...), and for social media profiles the tasks may contain, for example, the status messages or tweets the user has posted. The flow of events is illustrated in the Figure below.

![The service in a nutshell.](https://github.com/visuallabel/visuallabel.github.io/blob/master/wiki/images/task_analysis.png)

photos -> metadata
picasa -> 3rd party content service

placeholder

# 2 Front-end

placeholder

http://visuallabel.github.io/javadoc/visuallabel/documents.html
http://visuallabel.github.io/javadoc/visuallabel/index.html

https://github.com/visuallabel/ansible_playbooks

https://github.com/visuallabel/frontend_html

https://github.com/visuallabel/CAFrontEnd

# 3 Back-ends

placeholder

## 3.1 MUVIS

placeholder

https://github.com/visuallabel/MUVIS

## 3.2 PicSOM

placeholder

https://github.com/visuallabel/PicSOM

## 3.3 Summarizer

placeholder

https://github.com/visuallabel/summarizer

https://github.com/visuallabel/summarizer_web