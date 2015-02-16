Installing Wegas
------------------------
*   Install JDK >= 1.8.0
*   Install Glassfish version 4.1, full profile
*   Install PostgreSQL: http://www.postgresql.org/download/
*   Create a user with username *user* and password *1234*.
*   Create *wegas_dev*, *wegas_test* and *wegas_jcr* databases with owner *user*.
*   Download JDBC PostgreSQL driver (http://jdbc.postgresql.org/download.html) and place it in *GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/
*   For local installation (ie not maven release-profile) Download ehcache-2.9.0.jar and slf4j-api-1.7.7.jar and place them in GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/ and edit GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/classes/ehcache.xml to 
```xml
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://ehcache.org/ehcache.xsd" updateCheck="false" monitoring="autodetect" dynamicConfig="false" name='Wegas EHCache'>
<diskStore path="java.io.tmpdir/ehcache"/>
    <cache name="combo"
           maxBytesLocalHeap="30M"
           overflowToOffHeap="false"
           maxBytesLocalDisk="200M"
           transactionalMode="off">
        <persistence strategy="localTempSwap"/>
    </cache>
</ehcache>
```
*   Install and set up git: [http://help.github.com/win-set-up-git/]
*   Clone Wegas repository and modules:
```bash
git clone git://github.com/Heigvd/Wegas.git Wegas
cd Wegas
git submodule init
git submodule update
```
*  In Netbeans, right-click on wegas-project and click *build skip-test* in the *custom* menu
*  In Netbeans, right-click on wegas-app and click *run*



Advanced configuration
------------------------
*   Post editor pages (to see user preferences page)
    1. Open file wegas-app/db/wegas-app-pages.json
    2. Sending json to [http://localhost:8080/Wegas/rest/GameModel/0/Page](http://localhost:8080/Wegas/rest/GameModel/0/Page) using POST method and application/json for the Content-type header parameter.
*   Create PostgreSQL Connection pool
    *(not required if launching from Netbeans, since it will automatically use glassfish-resources.xml)*

```
asadmin create-jdbc-connection-pool --datasourceclassname org.postgresql.ds.PGSimpleDataSource \
    --restype javax.sql.DataSource \
    --property portNumber=5432:password=123:user=user:serverName=localhost:databaseName=wegas_dev jdbc/wegas_dev_pool
asadmin ping-connection-pool jdbc/wegas_dev_pool
asadmin create-jdbc-resource --connectionpoolid jdbc/wegas_dev_pool jdbc/wegas_dev  
```
*  Setting up properties
Put a _wegas-override.properties_ file in the classpath (GLASSFISHINSTALL/domains/YOURDOMAIN/lib/classes). This file will override _wegas.properties_. Typically contains system dependant and private properties.


Netbeans configuration
------------------------
In the NetBeans installation directory (e.g. C:\Program Files\NetBeans 7.x), edit the etc\netbeans.conf startup configuration. (On both Windows 7 and Linux, you will need to edit the permissions on this file to grant your user the rights to modify it.)

*  *optional* Force ISO-8859-1 or/and LF line endings
   Add *-J-Dfile.encoding=ISO-8859-1* or/and *-J-Dline.separator=LF* (may corrupt XML files) to netbeans_default_options line in netbeans.conf.
*  *optional* To increase the heap memory available to the IDE, replace the -J-Xms32m JVM parameter with the following:
   -J-Xms384m
*  *optional* To increase the IDE's permanent generation space (memory used for classes and static instances), replace the -J-XX:PermSize=32m JVM parameter with the following:
   -J-XX:PermSize=128m
*  *optional* Add the following parameters to improve garbage collection performance:
   -J-XX:+UseConcMarkSweepGC -J-XX:+CMSClassUnloadingEnabled -J-XX:+CMSPermGenSweepingEnabled
*  *optional* If you ever connect through a VPN, the following JVM setting will prevent connection refusals when accessing network resources (e.g. SVN and Maven repositories) through the IDE:
   -J-Djava.net.preferIPv4Stack=true¨


<!--
*   *optional* Enable comet support:
    - (Netbeans) right click on server >> properties >> check enable comet
*   *optional* Enable websocket support:
    - asadmin set configs.config.server-config.network-config.protocols.protocol.http-listener-1.http.websockets-support-enabled=true-->

<!--  
Apache Jackrabbit
  ------------------------
*   Copy *WEGASSRC*/wegas-app/src/main/setup/JRFile to _jcr.repository.basedir_ property (property specified in wegas.properties or wegas-override.properties).
*   Create database *jcr* with owner *user* in PostgreSQL.
*   **_(Deprecated)_** Download Java Content Repository API from http://repo1.maven.org/maven2/javax/jcr/jcr/2.0/jcr-2.0.jar, place it in *GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/ and restart Glassfish
*   **_(Deprecated)_** Download from http://www.apache.org/dyn/closer.cgi/jackrabbit/2.4.2/jackrabbit-jca-2.4.2.rar
*   **_(Deprecated)_** Deploy this file on Glassfish (Go to *http://localhost:4848/* >> *Applications* >> *Deploy...* )
-->  
