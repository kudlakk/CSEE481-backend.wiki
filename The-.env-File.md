In this project, there is a .env.example file in the root directory. This file is provided as an example of how to write a .env file to configure your environment. Before running your app, you will need to create a .env file in the root directory of your project. The contents of the .env file should reflect the contents of the .env.example file. The fields that need to be set as of now are:

- HOST - the base URL of the database host. For local development, this should be localhost or 127.0.0.1
- PORT - the port that the database can be accessed at. For local development, this will likely be the default port 5432
- DATABASE - the name of the database that the tables are located in. 
- DB_USER - the username used to access the database
- DB_PASS - the password used to access the database

Any questions contact kryzstof. Don't commit your .env file to this repository. More information on .env can be found here: https://github.com/cdimascio/dotenv-java