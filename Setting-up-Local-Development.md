# Database

To get the database running, you will need to download PostgreSQL 13. You can find installers here:
https://www.postgresql.org/download/

In addition, I'm using pgAdmin 4 to view the contents of the database. You can find that here:
https://www.pgadmin.org/download/

I'll flesh out this guide more whenever I set this up on my Windows machine. I used my Leidos mac to do initial setup stuff, and they have Leidos managed installers for all of this. The basic idea though is that you want to start up a Postgres server using PostgreSQL 13, and you can connect to it using pgAdmin 4. Inside pgAdmin, you can create tables and stuff for the server. On my end, I created a table called test_table with an integer id and a string name. Future goal is to create a universal schema for this db that we can all import and use. 

# Java Backend

The Java code is a Spring Boot application initialized with Spring Initializr which can be found [here](https://start.spring.io/). I used Spring 2.6.7, Jar packaging, Java 11, and Gradle as the package manager. For dependencies, I included: Spring Web, its necessary co-dependencies described [here](https://spring.io/guides/tutorials/rest/), and PostgreSQL JDBC driver.

I tried to make running the Java code as easy as possible, but I expect that we'll run into issues with differing OSes and project environments. Hopefully, you should be able to navigate to the root directory of the project and run `./gradlew bootRun`. A successful attempt of that will look like this:

<img width="1455" alt="Screen Shot 2022-05-13 at 9 40 38 AM" src="https://user-images.githubusercontent.com/46248021/168296279-cd5e3de3-24d7-446b-b2d2-b428703699b6.png">

If you have issues with that, lmk in our Discord. If you can't run from terminal, I assume you can run it from Eclipse using the next set of instructions.

### Importing into Eclipse

Importing into Eclipse should be pretty straightforward. Since I built the Spring Boot app on JDK 11, first make sure to install that from [here](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html).

Open Eclipse with any workspace, shouldn't really matter unless it does in which case we can talk about it. Once inside Eclipse, click File > Import...

<img width="520" alt="Screen Shot 2022-05-13 at 9 49 04 AM" src="https://user-images.githubusercontent.com/46248021/168297840-f8d8c18d-c3a1-47ba-afb6-0cb0c33ae639.png">

Next, click Gradle > Existing Gradle Project, then press "Next >"

<img width="591" alt="Screen Shot 2022-05-13 at 9 49 23 AM" src="https://user-images.githubusercontent.com/46248021/168297916-b58cc6a1-e0e9-46e8-806e-72934a7134db.png">

In the window where it asks you to select the project root directory, click "Browse..." and navigate in your file system to find the root directory of the Java project. In my case this is located at `/Users/kudlakk/Desktop/backend`.

<img width="610" alt="Screen Shot 2022-05-13 at 9 50 26 AM" src="https://user-images.githubusercontent.com/46248021/168298108-9c618877-8fdd-4e87-83fe-9959d0f8ef82.png">

In the next tab, you'll want to select the checkbox for "Override workspace settings" and ensure that "Gradle wrapper" is chosen for Gradle distribution. If you have issues with Eclipse's default JDK, you may have to set the "Java home" in this tab to point to the JDK 11 that was installed in step 1. 

<img width="604" alt="Screen Shot 2022-05-13 at 9 52 24 AM" src="https://user-images.githubusercontent.com/46248021/168298503-c73ab2dd-4467-426a-996d-32fe06aeaa66.png">

Once all these configurations are set, you should click "Next >" and see this:

<img width="610" alt="Screen Shot 2022-05-13 at 9 54 35 AM" src="https://user-images.githubusercontent.com/46248021/168298855-ff1ed784-d159-4b3e-974e-0bfbb0846ff7.png">

If there were errors with anything, you'll see them in this window. Assuming everything is good, you can click "Finish" and the project will import into Eclipse. It should look like this in the Package Explorer:

<img width="313" alt="Screen Shot 2022-05-13 at 9 55 41 AM" src="https://user-images.githubusercontent.com/46248021/168299053-7a778764-bfa0-4712-a1fa-6b428133257c.png">

To start the server, go to the Gradle Tasks tab in Eclipse and run the bootRun task. You should see output in the console. You can also start and stop the server from the Console after running the task.

<img width="926" alt="Screen Shot 2022-05-13 at 9 57 02 AM" src="https://user-images.githubusercontent.com/46248021/168299362-c77bda20-8205-40fe-a4a2-972cfaa33062.png">

<img width="925" alt="Screen Shot 2022-05-13 at 9 57 23 AM" src="https://user-images.githubusercontent.com/46248021/168299433-0693701c-8603-4121-8e7f-90411b7ecd55.png">


### Validation testing

While the server is running, you should be able to see content hosted at `http://localhost:8080/hello`

<img width="411" alt="Screen Shot 2022-05-13 at 10 01 59 AM" src="https://user-images.githubusercontent.com/46248021/168300467-0d586b33-e244-4d43-8054-77aee4124c70.png">

Additionally, if the database is running and the server is connected to it, you should be able to see content at `http://localhost:8080/database` (it just does a SELECT * of test_table). This assumes that you have created a table called "test_table", configured your .env file, and given test_table a schema with an integer primary key along with a string field. 

<img width="420" alt="Screen Shot 2022-05-13 at 10 03 04 AM" src="https://user-images.githubusercontent.com/46248021/168300673-4abc4358-7537-4817-96ff-86f06e083f91.png">

### Connecting to DB with Java

I used Java Dotenv for setting up environment variables to create db connections ([see here](https://github.com/cdimascio/dotenv-java)). There's a .env.example file in the root directory of the project. You will need to copy the format of this file into your own .env file also in the root directory of the project. Set the environment variables according to your local setup. Do **not** push your local .env file to this repo. I have included .env files in the .gitignore so that shouldn't be an issue. 





