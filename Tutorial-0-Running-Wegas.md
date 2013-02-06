Glassfish
------------------------
*   Install JDK >= 1.7.0
*   Install Glassfish v >= 3.1.2, full profile
*   *optional* Enable comet support:
    - (Netbeans) right click on server >> properties >> check enable comet
*   *optional* Enable websocket support:
    - asadmin set configs.config.server-config.network-config.protocols.protocol.http-listener-1.http.websockets-support-enabled=true
*   Put a _systemsettings.properties_ file in the classpath (domain1/lib/classes). This file contains system dependant and private properties. Base model :
```
########
# Mail #
########
mail.smtp.host=smtp.gmail.com
mail.smtp.username=[user]
mail.smtp.password=[password]
mail.smtp.auth=true
mail.smtp.starttls.enable=false
mail.smtp.port=465

#######
# JCR #
#######
jcr.repository.basedir=[...]glassfish3/glassfish/domains/domain1/JRFile
```
*   (Netbeans) Right-click on project and click on *Run*

PostgreSQL
------------------------
*   Download and install http://www.postgresql.org/download/
*   Create a user with username *user* and password *123*.
*   Create *wegas_dev* (and *wegas_test*) databases with owner *user*.
*   Download JDBC PostgreSQL driver (most likely 9.1-901 JDBC 4) from http://jdbc.postgresql.org/download.html and place it in *GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/
*   Create PostgreSQL Connection pool
    *(not required if launching from Netbeans, since it will automatically use glassfish-resources.xml)*
    - asadmin create-jdbc-connection-pool --datasourceclassname org.postgresql.ds.PGSimpleDataSource --restype javax.sql.DataSource --property portNumber=5432:password=123:user=user:serverName=localhost:databaseName=wegas_dev jdbc/wegas_dev_pool
    - asadmin ping-connection-pool jdbc/wegas_dev_pool
    - asadmin create-jdbc-resource --connectionpoolid jdbc/wegas_dev_pool jdbc/wegas_dev

Apache Jackrabbit
------------------------
*   Copy *WEGASSRC*/src/main/setup/JRFile to _jcr.repository.basedir_ property (property specified in systemsettings.properties).
*   Create database *jcr* with owner *user* in PostgreSQL.
*   **_(Deprecated)_** Download Java Content Repository API from http://repo1.maven.org/maven2/javax/jcr/jcr/2.0/jcr-2.0.jar, place it in *GLASSFISHINSTALL*/domains/*YOURDOMAIN*/lib/ and restart Glassfish
*   **_(Deprecated)_** Download from http://www.apache.org/dyn/closer.cgi/jackrabbit/2.4.2/jackrabbit-jca-2.4.2.rar
*   **_(Deprecated)_** Deploy this file on Glassfish (Go to *http://localhost:4848/* >> *Applications* >> *Deploy...* )

Github
------------------------
*  Set up git [http://help.github.com/win-set-up-git/]
*  git config --global user.name "Your Name"
*  git config --global user.email YourMail
*  mkdir Wegas
*  cd Wegas
*  clone git@github.com:Heigvd/Wegas.git

Netbeans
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
   -J-Djava.net.preferIPv4Stack=true