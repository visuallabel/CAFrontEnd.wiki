# Table of Contents  
[1 Introduction](#1-introduction)  
[2 Files](#2-files)  
&nbsp;&nbsp;[2.1 Libraries](#21-libraries)  
&nbsp;&nbsp;[2.2 SQL scripts](#22-sql-scripts)  
&nbsp;&nbsp;[2.3 Solr cores](#23-solr-cores)  
&nbsp;&nbsp;[2.4 Configuration files](#24-configuration-files)  
[3 Deployment](#3-deployment)  
&nbsp;&nbsp;[3.1 Build files](#31-build-files)  
&nbsp;&nbsp;[3.2 Ansible scripts](#32-ansible-scripts)  
[4 IDEs](#4-ides) 

# 1 Introduction

This page contains information on how to deploy the CAFrontEnd front-end platform, and what are the most important configuration files to modify.

# 2 Files

## 2.1 Libraries

The directory [lib](https://github.com/visuallabel/CAFrontEnd/tree/master/lib) contains all the required files for compilation and deployment, **except** _websocket-api.jar_ and _servlet-api.jar_. These files you must copy into the lib directory from your Apache Tomcat installation, or otherwise make sure they are available both at compile-time and at run-time.

## 2.2 SQL scripts

The file [databases.txt](https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/databases.txt) contains the details and "schema" for the database. The file [db_initial.sql](https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/db_initial.sql) contains creation scripts for the core platform database tables and the file [ca_initial.sql](https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/ca_initial.sql) has the scripts for creating tables for the content analysis service. Both files are required for the platform to work properly.

## 2.3 Solr cores

The directory [solr](https://github.com/visuallabel/CAFrontEnd/tree/master/db_scripts/solr) contains the configuration files for the two Solr cores required by the content analysis services. Where to deploy the files depends on the used Solr version. For Solr 5.X.X you can simply copy the files to /YOUR_SOLR_ROOT/server/solr/ and the cores should appear in Solr configuration interface. It might be required to restart the Solr instance.

## 2.4 Configuration files

The configuration files are located in the directory [conf](https://github.com/visuallabel/CAFrontEnd/tree/master/conf). For basic configuration, there is no need to modify the .xml files, with the exception of [log4j2.xml](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/log4j2.xml), which contains logging configuration. The basic configuration for log output is probably sufficient for most case, though.

The file [database.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/database.properties) includes the username/password configuration for the SQL server as well as the addresses for the both the SQL server and the Solr server, these should be modified to reflect your setup.

The file [quartz.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/quartz.properties) contains configuration options for the task scheduler. The default configuration is should be feasible for most cases, though it is recommended to modify the _org.quartz.threadPool.threadCount_ key to match the core/thread count of your system.

The file [system.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/system.properties) is the primary run-time configuration file. The most important key to change is _core.tut.pori.properties.bind_address_, which is used to create redirect links within the service. The value should be the publicly accessible URL of the service. The address can be either IP address or DNS address. 

Additionally, the Facebook ([facebook.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/facebook.properties)), Google ([google.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/google.properties)) and Twitter ([twitter.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/twitter.properties)) keys and settings should be changes to match the information of your own applications if you plan to use those services.

The file [fuzzy.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/conf/fuzzy.properties) contains configuration for the test back-end implementation (FuzzyVisuals).

Note that, modifications to the configuration files are _not_ updated for the running system, one must always restart the service (web application) for the modifications to take effect.

# 3 Deployment

The default build and deployment scripts use Apache Ant, and assume that the service is deployed to Apache Tomcat. It is also possible to deploy the service to other containers, though there are existing scripts only for Ant+Tomcat configuration. The [manual](https://ant.apache.org/manual/running.html) for Ant includes the basics for using Ant for deployment and this guide assumes that the reader has a basic understanding of the workings of the Ant tool. For using Ant with your preferred IDE (e.g. Eclipse), you should consult the IDE's documentation.

## 3.1 Build files

The file [build.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/build.properties) contains the configuration options for building and deploying the platform using Apache Ant. The file contains the paths, addresses and username/password configuration for Tomcat and you should update the values to match your installation. Additionally, you should modify (if you haven't already done so) the configuration of your Tomcat installation to allow access to the manager web application. The actual permissions required depends on the version of Tomcat you are using, but in general, modifying the file _conf/tomcat-users.xml_ in your Tomcat's installation directory by adding the line shown below should be sufficient.

`<user username="admin" password="password" roles="manager,manager-script"/>`

The file [build.xml](https://github.com/visuallabel/CAFrontEnd/blob/master/build.xml) is the build file you should use with Apache Ant. There file syntax uses the default Ant template, and there are five main build targets you can take advantage of:
* clean, this target removes the compiled files and cleans the build path.
* debug, this target can be used to print the configuration variables used by Ant.
* diagnostics, this target shows information about the build environment.
* deploy, this target will build, package and deploy the service (web application) to the address specified in the [build.properties](https://github.com/visuallabel/CAFrontEnd/blob/master/build.properties) file.
* package, this is similar to the deploy target, but it finishes after the webapp (.war file) has been created.

## 3.2 Ansible scripts

Deployment of a service to a newly installed operating system (oftentimes in virtualized quests) can be made a lot easier if steps to achieve a sensible environment are automated. This is where Ansible scripts come in handy. Repository [ansible_playbooks/cafrontend](https://github.com/visuallabel/ansible_playbooks/tree/master/cafrontend) contains scripts with the following steps in order to deploy the CAFrontEnd service to a computer running a Debian Jessie.

The Ansible scripts are assumed to be run on a system that
* has the required SSH keys installed (for accessing Git repositories and for target machines),
* can connect to the target machines over the network and has access to Internet,
* and has a sensible Java 8 build environment (including Apache Ant, Git) for compiling the source code locally.

Running the whole ansible playbook can be done with the following command

    $ ansible-playbook -i testing.inventory site.yml

Tasks carried out by specific playbooks:
* clone the source code repository ([initial-tasks.yml](https://github.com/visuallabel/ansible_playbooks/blob/master/cafrontend/initial-tasks.yml))
* install, configure and initialize databases (Solr and MySQL, [databases.yml](https://github.com/visuallabel/ansible_playbooks/blob/master/cafrontend/databases.yml))
* install and configure web utilities (Apache and Tomcat, [services.yml](https://github.com/visuallabel/ansible_playbooks/blob/master/cafrontend/services.yml))
  * Apache and mod_jk is used in communicating with Tomcat's AJP Connector (mount point defined in [main.yml](https://github.com/visuallabel/ansible_playbooks/blob/master/cafrontend/roles/apache/tasks/main.yml))
  * the following Apache modules will be disabled: autoindex
  * the following Apache Tomcat webapps will be removed: docs, examples, host-manager and ROOT
* Build and deploy front-end source codes and demo web pages ([cafrontend.yml](https://github.com/visuallabel/ansible_playbooks/blob/master/cafrontend/cafrontend.yml))

# 4 IDEs

There are no specific requirements for the IDE to use with the source code development or with the deployment process, and you can freely choose whatever IDE works best for your purposes.

Note that importing the source code as an existing Ant project to Eclipse will probably not work. If you have problems with importing the codes it is better to create a new Java project and select the project directory to be the [source code location](https://github.com/visuallabel/CAFrontEnd), and set the required build path variables manually.