A new project can be create by using the online [Spring Initializr](https://start.spring.io/) or similar plugins integrated into the IDE.

Select the settings for the intended project:
* Project: **Maven** 
* Language: **Java**
* Spring Boot version: e.g., **2.7.12**
* Packaging: **Jar**
* Java version: e.g., **17**
* Project Metadata such as maven group ID, arifact ID, name and description.

![Spring initializr](https://github.com/ReneRanzinger/audiobook.wishlist-backend/assets/2267640/111e188e-4f01-4084-a851-ba98bec28c7d)

As **Dependencies** select:
* Spring Boot DevTools (will allow to LiveReload the application while developing)
* Spring Web (will create a web application using a Apache Tomcat container)

Clicking on **Generate** will create the project and download a compressed version to your computer. These files can than be used as a starting point for the project by importing them as Maven project.