# Scripts

Here we will take a deeper dive into the different scripts we have added according to our needs. Some are very useful for developing in a DSpace environment.

Note that all the scripts can be found in the _`"script"`_ folder of the main DSpace root folder.

## App initialization script

Once the app is started with docker, we can execute the "setup.sh" file script to initialize elements in the DSpace app. To do so, run the following command: `bash scripts/setup/setup.sh`.

This script is composed of different elements:

-> **'setup.sh'**: The main script entry point. It connects to the main docker container instance and executes commands. It includes creation of users (admin & common), collections and communities. It also executes the python script.

-> **'setup.py'**: A second script that makes API calls for all the actions **'setup.sh'** is not able to handle. This includes creation of metadata schema and their fields, creation of groups, collections and management of their rights.

-> **'config/collections.json'**: Config file to define the collections that will be created. This config file can also provide workflow permissions for user groups.

-> **'config/groups.json'**: Config file to define the user groups that will be created.

-> **'config/schemas.json'**: Config file to define metadata schemas that will be created. You can define schemas and their corresponding fields.

-> **'config/users.json'**: Config file to define users that will be created including common users and administrator(s). This file contains name, email and password.  

-> **'config/logging.json'**: Configuration for the python script logging. 

-> **'log/*'**: A log folder where you can find details about each execution of the script.

In general this script is very useful if you want to clean up your DSpace install and quickly setup users, groups ...