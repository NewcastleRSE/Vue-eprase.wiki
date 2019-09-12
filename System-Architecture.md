# Middleware
The server component refers to the middleware application that sits between the database and the front-end client. It is based on a Spring Boot example application from Grokonez. The full example build tutorial can be found [here](https://grokonez.com/spring-framework/spring-boot/spring-security-jwt-authentication-postgresql-restapis-springboot-spring-mvc-spring-jpa#SignUp).

The server handles users and the assessments they complete and save. It is based on a Spring repository-service-controller structure and uses models to describe users and segments of the assessment. Users are authenticated using a username and password and further access to the application is provided using JSON Web Tokens.

![API](https://github.com/NewcastleRSE/ePRaSE-server/raw/dev/ePRaSE-diagram.jpeg)

![Data Model](https://github.com/NewcastleRSE/ePRaSE-server/raw/master/ePRaSE-data-model.jpeg)

![Data Flow](https://github.com/NewcastleRSE/ePRASE-server/raw/dev/ePRaSE-data-flow.jpeg)