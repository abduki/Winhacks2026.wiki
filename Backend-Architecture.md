our back end architecture is going to be split into the control service in the repository layer where we're going to be uh splitting up and organizing the back end in a feasible and professional setup.

As for the technologies and libraries we're using we're going to be using the Springboot 3 Framework 
As for dependencies that i decided to use I chose these following ones:

The Core Web Dependencies
- spring-boot-starter-web
- spring-boot-starter-actuator

These are the dependencies we're using for the databases and managing the SQ
- spring-boot-starter-data-jpa
- postgresql
- spring-boot-starter-flyway
- flyway-database-postgresql

These are the dependencies that we're using for the security and authorization if we can implement that
- spring-boot-starter-security
- spring-boot-starter-security-oauth2-client

These are some of the libraries we added for convenience
- lombok
- spring-boot-devtools
- spring-boot-docker-compose

These are some of the libraries we added for testing if we can even implement testing
- testcontainers
- testcontainers-postgresql