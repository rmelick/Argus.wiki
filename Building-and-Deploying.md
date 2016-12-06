[Building and Deploying](Building-and-Deploying)
***
# Building
If you cannot install docker locally, you will need to disable the docker images from the build or it will fail.
You can do this by running all maven commands with the `-DskipDocker` option (see
https://github.com/spotify/docker-maven-plugin#bind-docker-commands-to-maven-phases) for more details.

The argus project is made up of multiple subprojects, some of which are produce deployable artifacts.

## ArgusClient
[ArgusClient](https://github.com/salesforce/Argus/blob/develop/ArgusClient/README.md) is a worker service that
processes data produced by argus-web-services.  This project produces the following artifacts when `mvn install` is
called:
* a "jar-with-dependencies" that can be run from the command line.  It contains all transitive dependencies of the
client within a single jar file
* a docker image (salesforce/argus-client) that contains the jar-with-dependencies

## ArgusCore
[ArgusClient](https://github.com/salesforce/Argus/blob/develop/ArgusClient/README.md) is a java library used by the
other projects within argus.  It does not produce anything deployable, but does create the argus-core jar file when
`mvn install` is called.

## ArgusDocker
[ArgusDocker](https://github.com/salesforce/Argus/blob/develop/ArgusDocker/README.md) is not part of the maven project.
It contains docker-compose files for deployment that will be explained below.

## ArgusSDK
[ArgusSDK](https://github.com/salesforce/Argus/blob/develop/ArgusSDK/README.md) is a java library, similar to ArgusCore.
However, this library is used by java *clients* of Argus to easily build their requests to, and handle responses from,
the REST api in argus-webservices.  It does not produce anything deployable, but does create the following jars when
`mvn install` is called.
* argus-sdk : standard jar produced by maven.  This should be used when building a java client if you have proper
 build tools available like maven or gradle.
* argus-sdk-jar-with-dependencies : contains the code and all transitive dependencies of the argus sdk.  It is only
recommended to use this jar to build a client if you cannot use maven or gradle to handle transitive dependency
management.

## ArgusWeb
[ArgusWeb](https://github.com/salesforce/Argus/blob/develop/ArgusWeb/README.md) is a Angular nodejs application.  The
only artifact produced from `mvn install` is a docker image (salesforce/argus-web) containing the built node application.
### Building and running the node application locally
The node application can also be built and run locally.  It requires `npm` to be installed.  You can build and run it
by executing the following commands within the ArgusWeb folder
```
npm install -g bower
npm install -g grunt
npm install
bower install
```

## ArgusWebServices
[ArgusWebServices](https://github.com/salesforce/Argus/blob/develop/ArgusWebServices/README.md) implements the REST api
of argus.  A `mvn install` will produce the following artifacts
* argus-webservices.war: A war file that can be deployed with tomcat.
* argus-webservices-war-exec.jar: A standalone jar file that includes an embedded tomcat so it can be easily run locally.
* salesforce/argus-web-services docker image: Contains the war file installed into a tomcat 7 web server.


# Deploying
Argus supports being deployed into three different types of environments
1. [Docker](#Docker)
1. [Local without docker](#Local-without-docker)
1. [Production](#Production)

The diagram below shows what a very basic deployment looks like.
[[images/ArgusBasicArchitecture.png]]

* The argus-sdk is used by a client service written in java to communicate with the argus-webservices.
  * This is normally how metrics are posted into argus
* The user also interacts directly with the argus-web application.  Normal use cases include:
  * Creating and modifying alerts
  * Creating and modifying dashboards
* argus-webservices handles communications from the clients, including the following
  * if configured, authenticating users against ldap (not shown in diagram)
  * pushing metrics into kafka
  * executing queries against OpenTSDB
  * ??? something with alerts
* Multiple instances of argus-client are deployed
  * The ALERT instance does ???
  * The COMMIT_METRICS instance consumes metrics messages from kafka and stores them into opentsdb.  Using the kafka
  queue as a buffer for the metrics allows the system to scale to many metrics without requiring many instances of
  the relatively heavy argus-webservices tomcat server.  Instead, the argus-client is relatively lightweight and
  easily scalable.

## Docker
To deploy with docker, use the docker-compose files inside the
[ArgusDocker](https://github.com/salesforce/Argus/ArgusDocker/README.md) project.  All configuration files should
already be set up.

## Local without docker
To run argus without docker, you will deploy all of the services locally.

### 1) Deploy external systems
The absolute minimum requirements are
* kafka:
  * requires zookeeper
  * deploying https://github.com/spotify/docker-kafka is an easy way to get this running
* opentsdb:
  * requires hbase
  * deploying https://github.com/PeterGrace/opentsdb-docker is an easy way to get this running

For a more full fledged deployment, you should also deploy
* ldap
* redis
* postgres sql

### 2) Setup Configuration files
The argus-build.properties file in the root level of the repository should look like the following:
```
TODO
```

ArgusWeb/config/local.json should look like the following

Make sure that the ports used for kafka, zookeeper, opentsdb, ldap, redis, etc. agree with what you manually deployed

### 3) Build all java deployables
Make sure all deployables are built by running the following command
```
mvn clean install
```

### 4) Deploy argus-client
We will deploy 1 instance of the argusClient to consume metrics from kafka
```
cd ArgusClient
export ARGUSCLIENT_EXE=target/argus-client-2.2.1-SNAPSHOT-jar-with-dependencies.jar
export ARGUSCLIENT_CFG=../argus-build.properties
./client.sh COMMIT_METRICS
```

### 5) Deploy argus-webservices
```
cd ArgusWebServices
java -Dargus.config.private.location=../argus-build.properties -jar target/argus-webservices-2.2.1-SNAPSHOT-war-exec.jar
```
You can navigate to `http://localhost:8080/argusws/help` to see a description of all available endpoints.  It should
be similar to the following
[[images/argusws_help.png]]

### 6) Deploy argus-web
Since this is a node application, it has a different build process.  See
[https://github.com/salesforce/Argus/blob/develop/ArgusWeb/README.md]
#### Install node
This is different on different systems.  On mac, it is recommended to use homebrew
```
brew install node
```
#### 1st time setup to install bower and grunt
```
npm install -g bower
npm install -g grunt
```
#### Build and run argus-web
```
cd ArgusWeb
npm install
bower install
grunt
grunt replace:local
npm start
```
You can navigate to `???` to see the frontend

## Production
In production, you will likely be deploying the different components of argus on different machines, and will likely
have more instances of argus-client
