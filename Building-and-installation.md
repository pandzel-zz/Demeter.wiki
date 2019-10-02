It's easy to build and install Demeter.

## Install prerequisites

* Install Java Development Kit (version 8 or later), one of the following:
  - [AdoptOpenJDK ver 12](https://adoptopenjdk.net/?variant=openjdk12&jvmVariant=hotspot) (recommended),
  - [AdoptOpenJDK ver 8](https://adoptopenjdk.net/?variant=openjdk8&jvmVariant=hotspot),
  - [Oracle JDK ver 12](https://www.oracle.com/technetwork/java/javase/downloads/index.html#JDK12),
  - [Oracle JDK ver 8](https://www.oracle.com/technetwork/java/javase/downloads/index.html#JDK8).

  Note, currently continuous integration through [Travis](https://travis-ci.org/) uses JDK 8.

* Install Git:
  - Download from [https://git-scm.com/](https://git-scm.com/), choose the right version for your operating system.

* Install Apache Maven
  - Download link: [http://maven.apache.org/download.cgi](http://maven.apache.org/download.cgi),
  - Currently, Demeter is being build by Apache Maven ver. 3.6.0.

* Install Apache Tomcat 9
  - Download link: [https://tomcat.apache.org/download-90.cgi](https://tomcat.apache.org/download-90.cgi),
  - Setup instructions: [https://tomcat.apache.org/tomcat-9.0-doc/setup.html](https://tomcat.apache.org/tomcat-9.0-doc/setup.html).

* Install Apache Cassandra 3
  - Download link and setup instructions: [http://cassandra.apache.org/download/](http://cassandra.apache.org/download/)

## Build from sources
```
git clone https://github.com/pandzel/Demeter.git
cd Demeter
mvn clean install
```

## Deploy onto Apache Tomcat
  - copy `demeter-server/target/demeter-server-\<version\>.war` into `<TOMCAT_HOME>/webapps` directory,
  - Additional deployment information: [http://tomcat.apache.org/tomcat-9.0-doc/appdev/deployment.html](http://tomcat.apache.org/tomcat-9.0-doc/appdev/deployment.html).

[next...](https://github.com/pandzel/Demeter/wiki/Core-packages)