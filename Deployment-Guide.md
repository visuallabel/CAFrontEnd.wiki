https://github.com/visuallabel/CAFrontEnd

files
https://github.com/visuallabel/CAFrontEnd/tree/master/lib
- everything except websocket-api.jar & servlet-api.jar

https://github.com/visuallabel/CAFrontEnd/blob/master/build.properties
- the user for tomcat needs the permissions the required permissions for deploying the application. the permission names depend on the version of tomcat you are using, but an example case would be:
e.g. in tomcat-users.xml <user username="admin" password="password" roles="manager,manager-script"/>
https://github.com/visuallabel/CAFrontEnd/blob/master/build.xml
- debug - print the used configuration variables
- diagnostics - print information about the build environment
- clean - remove the compiled files (clean path)
- deploy - build, package and deploy the web application to the address specified in the build.properties

ansibles

db scripts
- solr
 - the actual location of the solr files depends on the solr version, in version 5.X.X you can simply copy all the files to /YOUR_SOLR_ROOT/server/solr/ and the cores should appear in solr. Solr restart might be required.
- sql (https://github.com/visuallabel/CAFrontEnd/tree/master/db_scripts/sql)
  - databases.txt (the table structure) https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/databases.txt
  - ca_initial.sql (content analysis service tables) https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/ca_initial.sql
  - db_initial.sql (tables for the core platform) https://github.com/visuallabel/CAFrontEnd/blob/master/db_scripts/sql/db_initial.sql

configuration files (https://github.com/visuallabel/CAFrontEnd/tree/master/conf)
- no need to touch the xml files in basic use cases, they contain the core configuration for the platform,
except https://github.com/visuallabel/CAFrontEnd/blob/master/conf/log4j2.xml which can be used to modify the logging level and behavior
 - https://github.com/visuallabel/CAFrontEnd/blob/master/conf/database.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/quartz.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/fuzzy.properties
- https://github.com/visuallabel/CAFrontEnd/blob/master/conf/system.properties

IDEs

Importing the source code as existing ant project to eclipse will probably not
work. It is better to create a new java project and select the project directory
to be the source code location (ca_frontend), and set the required build path
variables manually.

