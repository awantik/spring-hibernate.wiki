## Spring Boot
**Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications that you can "just run". We take an opinionated view of the Spring platform and third-party libraries so you can get started with minimum fuss. Most Spring Boot applications need very little Spring configuration.**

### Features
* Create stand-alone Spring applications
* Embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)
* Provide opinionated 'starter' POMs to simplify your Maven configuration
* Automatically configure Spring whenever possible
* Provide production-ready features such as metrics, health checks and externalized configuration
* Absolutely no code generation and no requirement for XML configuration

### Eclipse packages to be downloaded
* Spring IDE
* Spring Tool Suite
* SpringSource Tool Suite

## Components
### src/main/java
* Application.java - Starting Spring application from here, starts web server

### src/main/resources
* static    - it will contains all static resources like static html, images, css & js.
            - index.html will be by default homepage
* templates - this will contain all temples - thymeleaf,

### src/test/java
* This will test cases for all classes & controllers

### External Configuration with Spring Boot
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html

## Application : Spring Boot MVC 

Code : SpringBootMVC

* Create a web controller
* Developing web apps
* Test the App
* Add a homepage

## Application : Spring Boot MVC with JSP

Code : SpringBootMVCJSP

* Changes in the above application to have JSP as template page
* We make use of external configuration here

## Application : Spring Boot 
Code : SpringBootSchedular

@EnableScheduling - This will enable scheduler with the application
@Component - Class containing scheduled tasks, whose bean will be created

### @Scheduled
The function that is scheduled
* Annotation Options
  - fixedRate : The task is scheduled after fixed amount of time from the start of previous task
  - fixedDelay : The task is scheduled after fixed amount of time from the end of previous task