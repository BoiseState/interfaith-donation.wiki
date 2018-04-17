This page provides general information on how to set up various technologies used in this project.

## Importing a Spring Project
### Eclipse (Using Eclipse Oxygen)
1. Open Eclipse and select 'File -> Import'.
2. Open the "Maven" folder and select "Import Existing Maven Projects" and click "Next".
3. Choose the Spring project directory (in this case donation-api/) and select the project's pom.xml file in the checkbox menu.
4. Click "Finish". Your project should have imported successfully!

### IntelliJ (Using Github project)
1. Clone the Github project.
2. Open IntelliJ and click `Import Project`.
3. Navigate to the cloned directory and select the pom.xml file inside the `donation-api` folder then hit `ok`.
4. A window called `Import Project from Maven` will pop up. Simply hit `next`.
5. Select the project shown on the list. (Eg. org.interfaithsanctuary:donation-api:0.0.1-SNAPSHOT) and hit `Next`.
6. If you do not see default SDK on the list that means you have to click on the `+` icon to add your JAVA_HOME path.
7. Click `+` then select `JDK`. Select the folder where Java is installed (eg. jdk1.8.0_162) then click `next`.
8. Name the project OR leave it as `donation-api`.
9. Then click on `finish`.
10. Your project should be imported. Expand & select `org.interfaithsanctuary:donation-api` then do `build` & `run`.
***

## Starting Docker Container for Windows (for PostgreSQL database)
1. Install Docker (this requires Windows Pro) otherwise you should probably use a Linux VM
2. Create a new docker image using `docker build -t [container name] .`
3. Run your new image `docker run -d [container name]`
4. Continue with next set of steps

## Configuring IntelliJ with Docker Container Running PSQL DB
1. Make sure that you have the container ID by running `docker ps`.
2. Run `docker inspect <container-ID>` to get the IP address of your the docker container. Make sure to **save it**.
      * INFO: You will see a long output but if you look at the end, there will be `IPAddress` label (e.g: "IPAddress": "172.17.0.2").
      * INFO: You may see the link at step 10 for configuration with pictures.
3. Open IntelliJ and follow this path: `View -> Tool Windows -> Database.` (An attached window will pop up).
4. Click on the `+` sign, select `Data Source -> PostgreSQL` (another separate window will pop up).
5. If there is the message Download missing driver files in the lower part of the Data Sources and Drivers dialog that opens, click the Download link.
6. Use the following information to fill the page and click `Test Connection`
      * **The Name & URL field will automatically change based on your input below**
      * Host: IP address obtained from step 8
      * Port: 5432 (Should be filled already)
      * Database: charity
      * User: docker
      * Password: (empty)
7. Once you click on `Test Connection` you will see a green text saying `Successful`.
8. Click `apply` and then `ok`.
9. You should see the `charity@containerIP` on the `Database` window which you can expand to see the content of the `charity` database.
10. FYI: The tab on the left named `charity@containerIP` is where you execute the queries and the bottom window is the console.
      * MORE HELP: You may - [Click here](https://www.jetbrains.com/help/idea/running-a-dbms-image-and-connecting-to-the-database.html#connect_to_db) to see the configuration with pictures.
***
## Building the app to a device
Please note: Depending on the platform you are building for, you must have access to the binaries that come with their respective IDEs. For iOS deployment, XCode must be installed on the machine. For Android deployment, android studio must be on the machine. It is also important to note that an apple developer license ($99 annually) is required to deploy to an ios device, so android testing tends to be much easier. For more information about deployments to devices and testing, please visit [Testing your app](https://ionicframework.com/docs/v1/guide/testing.html). 
1. Go to the front end client portion of the project `cd front-end-client`  
2. Run `npm install` and `npm i -g ionic`  
3. Run `ionic cordova build android`
4. Run to run the project in its respective emulator `ionic cordova emulate android`
 or `ionic cordova run android` to deploy it on a live device connected to the machine.

if you are having troubles deploying to android because of the SDK licensing agreement, please visit [accepting the license agreement](https://stackoverflow.com/questions/39760172/you-have-not-accepted-the-license-agreements-of-the-following-sdk-components?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa) for help.
***
