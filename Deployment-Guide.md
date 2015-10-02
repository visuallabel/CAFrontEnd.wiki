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

configuration files (https://github.com/visuallabel/CAFrontEnd/tree/master/conf)
- no need to touch the xml files in basic use cases, they contain the core configuration for the platform,
except https://github.com/visuallabel/CAFrontEnd/blob/master/conf/log4j2.xml which can be used to modify the logging level and behavior
 - https://github.com/visuallabel/CAFrontEnd/blob/master/conf/database.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/quartz.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/fuzzy.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/system.properties

# 3 Deployment

https://github.com/visuallabel/CAFrontEnd/blob/master/build.properties
- the user for tomcat needs the permissions the required permissions for deploying the application. the permission names depend on the version of tomcat you are using, but an example case would be:
e.g. in tomcat-users.xml <user username="admin" password="password" roles="manager,manager-script"/>
https://github.com/visuallabel/CAFrontEnd/blob/master/build.xml
- debug - print the used configuration variables
- diagnostics - print information about the build environment
- clean - remove the compiled files (clean path)
- deploy - build, package and deploy the web application to the address specified in the build.properties

https://ant.apache.org/manual/running.html for using Ant with your preferred IDE, you should consult the IDE's documentation.

# 4 Ansibles

placeholder

# 5 IDEs

There are no specific requirements for the IDE to use with the source code development or with the deployment process, and you can freely choose whatever IDE works best for your purposes.

Note that importing the source code as an existing Ant project to Eclipse will probably not work. If you have problems with importing the codes it is better to create a new Java project and select the project directory to be the [source code location](https://github.com/visuallabel/CAFrontEnd), and set the required build path variables manually.