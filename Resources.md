This page lists out links to various resources that will be helpful if you are unfamiliar with specific technologies used in this project.

## Ionic
* [Installation](https://ionicframework.com/docs/intro/installation/)
* [UI Components](https://ionicframework.com/docs/components/)
* [Docs](https://ionicframework.com/docs/)

## Spring
### Importing a Spring Project into Eclipse (Using Eclipse Oxygen)
1. Open Eclipse and select File -> Import
2. Open the "Maven" folder and select "Import Existing Maven Projects" and click "Next".
3. Choose the Spring project directory (in this case donation-api/) and select the project's pom.xml file in the checkbox menu.
4. Click "Finish". Your project should have imported successfully!

### Importing a Spring Project into IntelliJ (Using Github project)
1. Clone the Github project 
2. Open IntelliJ and click `Import Project`
3. Navigate to the cloned directory and select the pom.xml file inside the `donation-api` folder then hit `ok`
4. A window called `Import Project from Maven` will pop up. Simply hit `next`
5. Select the project shown on the list. (Eg. org.interfaithsanctuary:donation-api:0.0.1-SNAPSHOT) and hit `Next`
6. If you do not see default SDK on the list that means you have to click on the `+` icon to add your JAVA_HOME path.
7. Click `+` then select `JDK`. Select the folder where Java is installed (eg. jdk1.8.0_162) then click `next`
8. Name the project OR leave it as `donation-api`
9. Then click on `finish`
10. Your project should be imported. Expand & select `org.interfaithsanctuary:donation-api` then do `build` & `run`

### Helpful Resources
* [Quick Start](https://projects.spring.io/spring-framework/#quick-start)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing JPA Data with REST](https://spring.io/guides/gs/accessing-data-rest/)

## Vue.js
* [Official Guide](https://vuejs.org/v2/guide/)