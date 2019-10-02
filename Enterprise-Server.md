Enterprise Server is a full implementation of OAI-PMH repository.

### Features
* Full support of OAI-PMH protocol,
* Apache Cassandra distributed data store,

# Installation and configuration

## Building from sources
Refer to section [Building and installation](https://github.com/pandzel/Demeter/wiki/Building-and-installation) for exact instructions.

## Creation of datastore

1. Download and install [Apache Cassandra](http://cassandra.apache.org/).
2. Create database schema from [demeter-schema.cql](https://github.com/pandzel/Demeter/blob/master/demeter-enterprise-manager/etc/demeter-schema.cql); Use Cassandra command line [cqlsh](http://cassandra.apache.org/doc/latest/tools/cqlsh.html#cqlsh) to execute the following statement: `<cassandra_home>\bin\cqlsh.bat -f <demeter_home>\demeter-enterprise-manager\etc\demeter-schema.cql`

## Deployment
Each web server offers different mechanisms for deployment. Refer to the user guide of your server for further instructions.<br>
If your server is an Apache Tomcat, the easiest way is just to copy `demeter-enterprise-server/target/demeter-enterprise-server-<version>.war` web application into the `<TOMCAT_HOME>/webapps` deployment directory and let the server unpack and install the application. Once its done, the application would be available at `http://<hostname>:<port>/demeter-enterprise-server-<version>` URL.

## Configuration
Use [Enterprise Manager](https://github.com/pandzel/Demeter/wiki/Enterprise-Manager) to configure service and add data.

[next...](https://github.com/pandzel/Demeter/wiki/Enterprise-Manager)