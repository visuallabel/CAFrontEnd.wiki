https://github.com/visuallabel/CAFrontEnd

files
https://github.com/visuallabel/CAFrontEnd/tree/master/lib
- everything except websocket-api.jar & servlet-api.jar

https://github.com/visuallabel/CAFrontEnd/blob/master/build.properties
https://github.com/visuallabel/CAFrontEnd/blob/master/build.xml

ansibles

db scripts
- solr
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


