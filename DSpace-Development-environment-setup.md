# DSpace Development environment setup

## Quick steps: How to install local dev env

### TOMCAT Version (DSpace v7.x)
1. Install & configure [Tomcat 9](https://tomcat.apache.org/download-90.cgi) (**MUST BE TOMCAT 9 AND NOT OTHER**) and start it on the 8080 port. The goal is to see the Tomcat default web page when browsing to 'http://localhost:8080'
2. Next configure Tomcat to use the _'dspace-installer'_ folder as the main root webapp. To do that, add a new file in `'[TOMCAT]/conf/Catalina/localhost'` called _'server.xml'_ with the following content: 

		<?xml version='1.0'?>
		<Context docBase="[DSPACE]/dspace/target/dspace-installer/webapps/server" reloadable="true"/>

	Replace [DSPACE] with the path of your installation. This will allow Tomcat to access the dspace instance at 'http://localhost:8080/server'.

	> **Make sure that Tomcat has enough permissions to access (READ/WRITE) the dspace build folder ([DSPACE]/dspace/target/dspace-installer).**
3. In `'[TOMCAT]/conf/server.xml'` change the 'localhost:8080' connector to the following:


		<Connector port="8080" protocol="HTTP/1.1"
		       		connectionTimeout="20000"
		       		redirectPort="8443"
		       		maxParameterCount="1000"
		       		disableUploadTimeout="true"
                                relaxedQueryChars="[,]"
		       		URIEncoding="UTF-8"/>

4. Configure the command lines argument for the JVM, add: `-Dfile.encoding="UTF-8"`, `-Ddspace.dir="[ABSOLUTE_PATH_TO_DSPACE_INSTALLER]"` & `-Xmx512M -Xms64M`. (in catalina.sh)
5. (*Optional*) You can change application log level adding a JVM argument: `-Dlog_level=[ERROR|WARN|INFO|DEBUG]`. (in catalina.sh)
5. (*Optional*) If you want, setup your IDE to manage the Tomcat server.
6. Clear your java packages by running `mvn clean` (in DSpace root folder), then run `mvn package` to create the build folder.
7. (*Optional*) Run `sudo ant init_installation` in '[DSPACE]/dspace/target/dspace-installer'
8. Start/Restart Tomcat and browse to 'http://localhost:8080/server' where you should see the HALL browser of Dspace.

### Java version (since DSpace v8.x)

1. Edit you `local.cfg` to set `dspace.dir` parameter
2. Run commands
```
mvn clean package
export DSPACE_LOCAL_DIR=/path_to_dspace.dir
java -jar "${DSPACE_LOCAL_DIR}/webapps/server-boot.jar" --dspace.dir="${DSPACE_LOCAL_DIR}"
```