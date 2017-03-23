## Understanding Messaging Service
### Introduction
* JMS is an API that provides the facility to create, send & read messages. 
* It provides loosely coupled, reliable & asynchronous communication.
* Technique to communicate application or software components
* Used to send message from one application to another

### Two types of messaging
* Point to Point, Queue - Message is delivered to one reciver only. Queue is used for infrastruture
* Publisher-Subscriber, Topic - Messages are hold & delivered.

### Dependencies
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-activemq</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.activemq</groupId>
            <artifactId>activemq-broker</artifactId>
        </dependency>

        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
    </dependencies>

### Steps
* @EnableJms on Application class
* Create two beans in application class
  - Create Listener Container Factory Bean - Servelet capable of listening messages
  - Message converter bean - Serelize message to json

### Configuring Listener
* In a component class 

    @JmsListener(destination = "mailbox", containerFactory = "myFactory")

* The function following the above code is executed when a message have destination of mailbox
* containerFactory is provided by listener container bean.

### Application : Spring Java Messaging Service
An async infra for messaging between components in spring application

## Understanding Websockets & applications
* WebSockets is an advanced technology that makes it possible to open an interactive communication session between the user's browser and a server. With this API, you can send messages to a server and receive event-driven responses without having to poll the server for a reply.
* Applications are - stock ticking, score updates, browser based chat 

## Spring WebSocket - Developing a light weight browser based chat application.
Websockets are Socket connection over browser using SockJS.

### Message Broker
* Annotate messagebroker class with @EnableWebSocketMessageBroker
* This is the entity in the websocket server, that receives message from client & decides where to forward & what to do. 
* Extend AbstractWebSocketMessageBrokerConfigurer to make it message broker class.
* Message class - Anything & everything about message
* Two types of message broker - /topic, /queue - details below
* Configure end-point, for anybody to reach the server use this end-point

### Configuration 
* Annotated with @Configuration & @EnableWebSocketMessageBroker
* @EnableWebSocketMessageBroker - This class will provide message broker configuration
* Configure MessageBroker. there are two types of message broker 
   - Queue - One to One, this is queue based. 
   - Topic - One to Many.
* MessageBroker needs to enable it's application name "/app". Whenever the url is "/app", it is going to this message broker.
* Configure end-point here. This the the point to which SockJS connection gets established.

## Flow
### Server Side
For WebSocket Configuration
* MessageBroker starts
  - gets configured of type queue(one to one) or topic(one to many)
  - gets associated with app name ("/app")
* Create end-point "/gs-guide-websocket" at server

For Controller
* @MessageMapping provides the url which will receive the messages.
* @SendTo sends message to the subscribed group.
* Message is send to client in JSON format

### Client Side (app.js)
* When client does a connect, use end-point started by server
* Client needs to tell the server which group it wants to subscribe
* Client sends message at "/app/hello". "/app" is consumed by messagebroker & "/hello" is consumed by controller
* Client on receiving the message parses & show the message


### connect() at app.js
* Create a SockJS with end-point information
* Stomp Client gets created 
* Connect to websocket server
* Subscribe to a group, it will receive messages published to that group 

### sendMesg() at app.js
* Convert text into json format & send to connected websocket 

 <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-websocket</artifactId>
        </dependency>

        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>webjars-locator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>sockjs-client</artifactId>
            <version>1.0.2</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>stomp-websocket</artifactId>
            <version>2.3.3</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>bootstrap</artifactId>
            <version>3.3.7</version>
        </dependency>
        <dependency>
            <groupId>org.webjars</groupId>
            <artifactId>jquery</artifactId>
            <version>3.1.0</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
 </dependencies>