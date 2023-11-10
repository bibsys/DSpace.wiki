# UCLouvain's contribution structure

Our goal is to prevent any modification on the core of the main DSpace-CRIS application. We want to keep track of our changes while staying synchronized whit the main [_"dspace-cris-7"_](https://github.com/4Science/DSpace) branch from which we forked this project.

That being said, **we decided to store all our additional files in a separated folder called _"dspace-uclouvain"_**. It will store new class definitions, configurations files and everything UCLouvain needs on top of the current DSpace application. 
In order for that to work, we needed to modify the maven configuration of the DSpace project.

## **_Maven_** & **_'pom.xml'_** structure

DSpace-CRIS project uses a very specific folder structure. In fact, it is subdivided in many modules that are being imported when compiling the app for development or production purpose. Building processes are managed by **_"pom.xml"_** configuration files. There is one main _"pom.xml"_ for the global configuration and then one per module. 

> #### Here is a tree representation of a DSpace project and his config files: 
>```
>DSpace
>│   ... 
>│   pom.xml
>│   ...
>└───module_folder1
>│   │   pom.xml
>│   │   ...
>│
>└───module_folder2
>│   │   pom.xml
>│   │   ...
>└─── ...
>```

In fact, every module you want to compile has to be present either in the main _pom.xml_ file or in the dependencies of a module that is already in it. The compile process can be launched via the _**"mvn package"**_ command and will produce a _"target"_ folder in every module which contains, among other things, the corresponding _".jar"_ file.

Once the jar files are created, we need something to regroup them into the "dspace-installer" folder which will be used by **ant** when installing. This is described in the pom.xml of the "dspace" module folder. You can find the following section which define the **_"assembly"_** profile (+- line 50):

```xml
        <profile>
            <id>assembly</id>
            <activation>
                <property>
                    <name>!distributions</name>
                </property>
            </activation>
            <build>
                <plugins>
                   <!-- Assemble 'target/dspace-installer' using 'assembly.xml' -->
                   <plugin>
                        <artifactId>maven-assembly-plugin</artifactId>
                        <inherited>false</inherited>
                        <configuration>
                            <attach>false</attach>
                            <finalName>${project.artifactId}</finalName>
                            <descriptors>
                                <descriptor>src/main/assembly/assembly.xml</descriptor>
                            </descriptors>
                        </configuration>
                        <executions>
                            <execution>
                                <phase>package</phase>
                                <goals>
                                    <goal>single</goal>
                                </goals>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
```

However the build process is also closely related to the _"dspace-server-webapp"_ module. It is in its configuration that you will need to import all the modules in order to find your jars in the final build folder _"dspace-installer"_.


## How we added our module

Our will was to add a new "module_folder" to add code for our customizations made on the application without changing any other provided module's code.

### 4 steps to add a new module:

1. #### Create your module 
    To create a new module with maven we can type in the following command: **_"maven mvn archetype:generate -DarchetypeArtifactId=maven-archetype-quickstart -DgroupId={groupId} -DartifactId={artifactId}"_** where **{groupID}** and **{artifactId}** sould be set to fit your module.
    > Once your module is created don't forget to add the required dependencies.

2. #### Add it to the global "pom.xml" configuration file 
    Now we can add the module to the global "pom.xml" configuration file. To do so, create a new module profile along the existing ones. Also, import it as a dependency in the ```<dependencyManagement>``` section.

3. #### Add it to the "dspace-server-webapp" pom.xml
    We also need to add it as a dependency in the _"dspace-server-webapp"_ module which manage part of the creation phase for the _"dspace-installer"_ folder. To do so, add a `<dependency>` tag in `<dependencies>` (dspace-server-webapp/pom.xml) by specifying the "groupId" and the "artifactId" of the module. 

4. #### Rebuild your docker image or application files with maven