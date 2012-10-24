##Liquibase setup##
1. Download liquibase [command line tool](https://github.com/downloads/liquibase/liquibase/liquibase-2.0.5-bin.zip). Extract it anywhere.
1. Add postgreSQL jdbc driver to liquibase directory.
1. (Optional) Create a property file _liquibase.properties_ in liquibase directory to avoid command line parameters.
```
driver=org.postgresql.Driver
# Path matching wegas root; JDBC driver
classpath=[somepath]/Wegas/src/main/resources;postgresql-9.1-901.jdbc4.jar 
url=jdbc:postgresql://localhost:5432/wegas_dev
username=user
password=123
changeLogFile=META-INF/db.changelog.xml # default changelog to use, relative to classpath
### DIFF params ###
referenceUrl=jdbc:postgresql://localhost:5432/wegas_dev
referenceUsername=user
referencePassword=123
```

##Usage##
Using command line (assume: current directory is liquibase directory and liquibase.properties is set)
