# UCLouvain's contribution structure

Our goal is to prevent any modification on the core of the main DSpace-CRIS application. We want to keep track of our changes while staying synchronized whit the main [_"dspace-cris-7"_](https://github.com/4Science/DSpace) branch from which we forked this project.

That being said, **we decided to store all our additional files in a separated folder called _"dspace-uclouvain"_**. It will store new class definitions, configurations files and everything UCLouvain needs on top of the current DSpace application. 
In order for that to work, we needed to modify the maven configuration of the DSpace project.

## **_Maven_** & **_'pom.xml'_** structure

DSpace-CRIS project uses a very specific folder structure. In fact, it is subdivided in many modules that are being imported when compiling the app for development or production purpose. Building processes are managed by **_"pom.xml"_** configuration files. There is one main _"pom.xml"_ for the global configuration and then one per module. 

> Here is a tree representation of a DSpace project and his config files: 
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

Our will was to add a new "module_folder"

## How we added our module
