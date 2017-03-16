## Module 1 Topics
***

* Introduction to Spring
* Features of Spring Framework
* Custom Annotation - Getting entry into the world of declarative programming
* Reflection - Understanding how Spring Framework was written
* Spring Dependency Injection or Inversion of Control
* Understanding ApplicationContext, Beans, Container
* Configure spring application - Annotation & XML

***

### Introduction to Spring
#### Framework
* Enforces the guidelines to developers, so that projects are framework dependent not developer dependent
* Provides stability to product

#### Libraries
* Provides utilities to developer to reduce coding effort.

#### Key Points about Spring Framework
* Comprehensive infrastructure support for developing robust Java based application really fast.
* Spring helps development teams everywhere build simple, portable,  fast and flexible JVM-based systems and applications.
* Sometimes called framework of frameworks - You can have any other framework along with it like Hibernate, JSF, EJB etc.

***

### Architecture & Features of Spring Framework 
* Dependency Injection
* Aspect-Oriented Programming including Spring's declarative transaction management
* Spring MVC web application and RESTful web service framework
* Foundational support for JDBC, JPA, JMS

![architecture](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/images/spring-overview.png)
***

### Custom Annotation - Getting entry into the world of declarative programming
#### Framework & Application Interaction
* Frameworks define annotation. This is done using @interface
* Application uses the defined annotation. Application use @YourDefinedAnnotation to tell framework to to deal with.
* Framework finds places where the annotation was used.And, it interprets accordingly. This is achieved using Reflexions.

#### Annotations
* Mechanism for declarative programming.  

#### Types of Annotations
* Marker Annotation - No arguments in annotation
* Single-Value Annotation - Accepts Single arguments
* Multi-Value Annotation - Accepts multiple values as arguments

#### Create a Basic Annotation
* Annotations are created by using @ sign, followed by the keyword interface, and followed by annotation name.
  @interface MyAnnotation{ ...}
* Members can be declared but looks like methods. We should not provide implementation for these members.
 
>     @interface Bean{
>       Sting name();
>     }

>     @Bean(name="abc")

* All annotations extends java.lang.annotation.Annotation interface. 
* Use 'default' to assign default value to member

#### Retention Policy
* Annotation retention policy. The constants of this enumerated type describe the various policies for retaining annotations. They are used in conjunction with the Retention meta-annotation type to specify how long annotations are to be retained.
  1. CLASS - Annotations are to be recorded in the class file by the compiler but need not be retained by the VM at run time. Appear in decompiled class, but can't be inspected at run-time with reflections like getAnnotation()
  2. RUNTIME - Annotations are to be recorded in the class file by the compiler and retained by the VM at run time, so they may be read reflectively.
  3. SOURCE - Annotations are to be discarded by the compiler. Won't appear in decompiled class.

### Reflexion
#### Introduction 
Mechanism to examine & modify behavior of a class at runtime. Frameworks use reflection to understand Application programmer annotation meaning. 

#### getAnnotations(AnnotationName.class)
Checks if the class/function have the annotation 'AnnotationName', if present returns an annotation object.
Use it on class to get class annotation & on method to get method annotation. Can work on .class & .getMethod

#### getMethod("methodname")
Checks whether method is present in class & returns method object if it is. 
 
***

### Spring Dependency Injection or Inversion of Control
IoC is a mechanism where objects define their dependencies, that is, the objects they work together. The container/spring injects those dependencies after creation of beans. This is inverse of regular process & hence called Inversion of Control. This is same as dependency injection. 

1. If there are two completely unrelated classes, changes in one will have no impact on other. 
2. Classes cannot work without relationships with other classes.
3. So, there needs to be a mechanism to connecting classes (dependency).
4. Dependency between classes was solved by making dependency class member of dependent class.
5. By making one class member of other class, it becomes responsibility of the dependent class to take care of everything.

### Types of Coupling
* Not coupled - Changes in once classhas no relevence in other class.
* Tightly coupled - Changes in one class costs other class to change as well.
* Loosely Coupled - Two classes are related but changes in one don't have impact on other. 

## Terms
* Dependent Class - e.g. CarShowroom, The class which is dependent on dependency class
* Dependency Class - e.g. Car, The class which is being dependent on.

### Definations
* Beans - Object of a POJO classes.
* Container - Holder of all beans

## Annotations
1. @Configuration - This tells spring framework about the class that is capable of providing functions to create beans 
2. @Bean - This tells spring framework about the functions capable of creating beans 
3. @Scope - This tells spring the object type - singleton or prototype. 
4. @Qualifier - Tells which bean to connect
5. @Autowired - Connect dependency to dependent
6. @Component

### What Spring provides ?
* It takes the responsibility of object creation & entire life-cycle.
* It creates both dependent class objects & dependency class objects.
* It wires/develops the responsibility of correcting objects/beans of different classes.
 
* ApplicationContext - Using this interface, application can request spring framework to create objects. 
* AnnotationConfigApplicationContext - Implementation class
* Beans by default are singleton.@Scope can be used to make them prototype

### Using Spring to create objects
* Create a Maven Project, add dependecies

>     <dependency>
>     <groupId>org.springframework</groupId>
>     <artifactId>spring-context</artifactId>
>     <version>4.3.1.RELEASE</version>
>     </dependency>

### ApplicationContext
* This is an interface provided by Spring Framework.
* The main purpose of application context is to provide configuration to the spring application.
* There are many implementation of this interface
  - AbstractApplicationContext
  - FileSystemXmlApplicationContext
  - AnnotationConfigApplicationContex
  - XmlWebApplicationContext

* For e.g. AnnotationConfigApplicationContex takes class name as an input. This class provides mechanism to build beans. 
  - When we run the application, spring take's the argument class of AnnotationConfigApplicationContex.
  - @Configuration tells spring framework that this class will contain functions that is capable of creating beans.
  - @Bean tells spring that the function following it should be executed to create beans in the startup.
  - The beans will be floating in the Spring Container.

### Type of Beans
* Unnamed Beans - beans created without name @Bean. It should be only one, or else creates confusion to spring framework.This is also known as wiring by type.
* Named Beans - beans created with name  @Bean(name="bata2"). This is used in wiring by name.
 
### Scope
* Singleton/Default - On every getbean, it returns reference of the same object.  
* Propotype - On every getbean, it returns reference of new object. The bean is created during getContext.
* Request - The bean with @Request scope is alive in the lifetime request message only.
* Session - The bean with @Session scope is alive in the lifetime request message only.

Creation of singleton bean happens only in bootup. 
Everytime you do a getBean for a Prototype bean, a new object is getting created.  


### Types of auto-wiring
* When spring boots up ( when you start the application ), it identifies the dependencies by finding @Autowired.
* It looks for the dependent beans in Spring Container. And, it connects the beans.
* During bootup reading bean configuration file, spring would have created beans.
* By Type - Spring tries to find dependency bean of dependent class using only type information. If no confusion is raised ( not a case of multiple beans of same type )
* By Name - Using @Qualifier, application code can tell the specific bean the dependent class has dependency. And, it connects to it.
* A Prototype bean can be dependent on singleton bean. And, vice-versa  