### Setting up Argus:

Argus is currently built on top of OpenTSDB(for storing metric time-series data and annotations), RDMBS(for storing Dashboard and Alert metadata), Kafka, an LDAP server(Argus is user-aware. It authenticates each call for a user against this LDAP server) and an optional Redis cache.

Instructions on installing these can be found at the following links:

* [OpenTSDB](http://opentsdb.net/docs/build/html/installation.html#id1)
* [Kafka](http://kafka.apache.org/documentation.html#quickstart)
* [PostgresSQL](https://wiki.postgresql.org/wiki/Detailed_installation_guides) - You can use any RDBMS of your choice. We have tried using PostgresSQL and Apache Derby.
* [Redis](http://redis.io/topics/quickstart)

You also need a web servlet container to run the war file that gets built as part of the build process. We use Tomcat. Instructions on getting tomcat up and running can be found [here](https://tomcat.apache.org/tomcat-7.0-doc/appdev/installation.html).

Once you all these components up and running, it’s time now to download Argus, build it and configure and deploy it in a local environment.

### Download Argus source and build it:

- Download Argus from Github.

[[images/git_clone.png]]

- cd into the Argus directory and list all the files.

[[images/all_dirs.png]]

  * ArgusCore - This is the core directory which contains all the business services.
  * ArgusClient - We will talk about this in detail at a later point. 
  * ArgusWebServices - This contains RESTFul services that wrap the core services and expose them to users as web service endpoints. 
  * ArgusWeb - This is Argus stock UI. Argus embraces a complete service oriented architecture. To that end, our UI contains no dynamic content, just static js, css and html5 that eventually call into the web service endpoints.
  * argus-build.properties - These are the properties that are used for two specific purposes, which are configuring the build of Argus and specifying the runtime configuration for integration tests.  The only required properties are those that start with ‘build.*”.  Optionally you can set any other Argus runtime configuration in order to wire up Argus to systems required to run the integration tests.  Below is an example configuration file.

```java
/* 
The persistence unit definition. Here we’re using in memory derby. 
Whatever persistence unit you add here will get packaged with the artifact.  
You’ll want to change it depending on whether you’re testing or running in production.
*/
build.property.persistence.unit=<provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>\n    <exclude-unlisted-classes>false</exclude-unlisted-classes>\n    <properties>\n      <property name="javax.persistence.schema-generation.database.action" value="drop-and-create-tables"/>\n      <property name="javax.persistence.jdbc.driver" value="org.apache.derby.jdbc.EmbeddedDriver"/>\n      <property name="javax.persistence.jdbc.url" value="jdbc:derby:memory:argus;create=true"/>\n      <property name="javax.persistence.jdbc.user" value="root"/>\n      <property name="javax.persistence.jdbc.password" value="root"/>\n      <property name="eclipselink.ddl-generation" value="drop-and-create-tables"/>\n      <property name="eclipselink.logging.level" value="SEVERE"/>\n      <property name="eclipselink.logging.parameters" value="true"/>\n      <property name="eclipselink.target-database" value="DERBY"/>\n      <property name="eclipselink.canonicalmodel.subpackage" value="unit"/>\n    </properties>

/*
Indicate in the web.xml whether secure cookies should be used.
*/
build.property.secure.cookies=true

/*
The following properties are regular Argus configuration, but are just used to configure 
the integration tests. None of these get packaged with the artifact. These are described 
in detail in [service-level](#service-level-properties) properties.
*/
system.property.log.level=ERROR
system.property.mail.enabled=false
service.property.mq.connection.count=2
service.property.mq.endpoint=vm\://localhost?broker.persistent\=false
service.property.auth.ldap.authtype=simple
service.property.auth.ldap.endpoint=ldaps://ldaps.yourcompany.com:636
service.property.auth.ldap.searchbase=OU=users,DC=yourcompany,DC=com:OU\=robots,DC\=yourcompany,DC\=com
service.property.auth.ldap.searchdn=CN=ldap_search_user,OU=users,DC=yourcompany,DC=com
service.property.auth.ldap.searchpwd=ldap_search_user_password
service.property.auth.ldap.usernamefield=sAMAccountName
service.property.tsdb.connection.count=2
service.property.tsdb.endpoint.read=http://tsdbreadendpoint:4466
service.property.tsdb.endpoint.timeout=10000
service.property.tsdb.endpoint.write=http://tsdbwriteendpoint:4477
```
- Return back to the parent Argus directory.
- Once you have correctly set the above properties, run maven install/package within Argus directory. (Make sure you have maven installed on your system before you run this command). At the end of this command, you should see something like this:

[[images/mvn_install_success.png]]
	
If everything went well, the build process should have created a target directory under each of the above mentioned projects (except for ArgusWeb). We will need the following 2 deployables:
```
ArgusWebServices/target/argus-webservices-version-SNAPSHOT.war
ArgusClient/target/argus-client-version-SNAPSHOT-jar-with-dependencies.jar
```

Before you can deploy the web application archive (.war) file that got generated as part of the above process, let’s see how we can configure Argus to use the different services (OpenTSDB, Kafka, Redis etc.) mentioned at the beginning of the quick start guide.

### Configure Argus:

Check out the [configuration](Configuration) page to see how you can configure Argus. 

### Deploy the Web Services:

You can now deploy the argus-webservices-<version>-SNAPSHOT.war which was generated by the above build process into your Tomcat webapps directory (or any other server’s respective apps directory).
Start tomcat (or your favourite web server) and navigate to the following url:
	
http://localhost:port_web_server_listens_on/name_of_your_war/help

You should see a page like this:

[[images/argusws_help.png]]