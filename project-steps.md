Eureka-server
 
What is Eureka Server?
  
Eureka is a service registry.

Microservices register themselves with Eureka Server.

Clients (other microservices or gateways) query Eureka to discover services instead of hardcoding URLs.

Step -1 => create spring boot project with dependenceis Eureka Server,Spring Boot DevTools and check in pom.xml
Step -2 => Configure application.properties, please check application.properties for details
Step -3 => Set @EnableEurekaServer annotation for main spring class EurekaServerApplication
Step -4 => Now run the spring boot app, and check the http://localhost:8761 , we can see the eureka server dashboard


           
           
           