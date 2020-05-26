# PMDB - Personal Movie Database

PMDB started as an educational project to explore some Java web development technologies while on furlough due to the COVID-19 crisis.  When in the enterprise big-business world, you often end up spending a lot of time on business needs, and not as much time on learning Java technologies of interest.  This period of time serves an an opportunity to focus more on Java technologies of personal interest and working with frameworks I might not get to work on while on the job.

From a user perspective, PMDB provides a way to create a lists of movies which can be tagged with any number of attributes.  Those lists can be searched, shared with other users, and associated and populated from movies listed on the Internet Movie Database (IMDb).  Theses lists can be imported and exported from and to MS Excel files, and if so desired, stored by PMDB on the Amazon Web Services (AWS) cloud.  Whether you are out, unsure if that movie on sale is already in your movie cabinet, or want a friend to be able to see what movies you have, the Personal Movie Database provides you web based mobile friendly access to your movies (assuming you keep it up to date).  

PMDB is still a work in progress.  While functional, it is still under development and is still missing some elements that a fully professional project should have.  This is noted below in the lists of what this project demonstrates and does not demonstrate.  You can also check out the project page to see what features are still in the works, or to add new issues or features you think the project needs.

This project is not affiliated with the Internet Movie Database (IMDb) nor the Open Movie Database (OMDb).

## Screenshots

Home page where you can view, sort, and search one of your movie collections:
![pmdb-movie-list](https://user-images.githubusercontent.com/33606130/82614157-bd303000-9b8c-11ea-8477-7618da611bf9.png)

IMDB Search page where you can find and add movies to your movie collection:
![pmdb-imdb-search](https://user-images.githubusercontent.com/33606130/82402756-d5843b80-9a22-11ea-8e1b-69ede3f4906c.png)

Manage Collections page, where you can see what movie collections you have access to and share your collections with others:
![pmdb-manage-collections](https://user-images.githubusercontent.com/33606130/82403188-da95ba80-9a23-11ea-8e78-93da28a6013a.png)

## What This Project Demonstrates

* Integration of multiple popular frameworks and techniques into one functioning application (full stack)
* Spring MVC
* Spring security with role based authorization
* i18n support (but not implementation)
* configuration of view resolver with Thymeleaf
* extension of Thymeleaf with dialects to support Thymeleaf hierarchical layout and spring security enhancements
* configuration of message converter to support JSON reponses for AJAX requests with Jackson
* configuration for document uploads
* integration of AWS DynamoDB using spring-data-dynamodb for JPA-style repositories
* utilization of JNDI for data source retrieval
* integration of transaction manager for database transactions
* utilization of PropertySourcesPlaceholderConfigurer for resolving properties
* integration of Bootstrap and other front end styling and scripting for the user interface.
* Spring forms validation
* Web application configuration through JavaConfig
* Utilization of Java 8+ techniques including lambda expressions and streams API (Newly added; yes, if you look back at earlier code, I was lazy and fell back on old habits and did not have this included from the beginning, even though I probably should have.  This has been rectified.  Yell at me if you think I'm missing anything.)
* Utilization of REST web services client with Jersey

## What This Project Does Not Demonstrate...Yet...

* Testing and code coverage:  The rapid development of a functioning prototype application required foregoing implementing comprehensive tests early on.  Now that the prototype is complete, unit and integration tests are under development and will be part of any further added features moving forward.
* i18n implementation:  While the application has the necessary configuration for internationalization, it does not yet have the implementation.  Actual implementation is on the todo list.
* Providing REST web services to other clients.  I'm not sure this application has any need to provide web services to other clients, but it would be a nice feature to add, and I'm considering it.
* Spring domain object security.  The movie collections sharing of this application currently handles collection sharing within the service layer, but is an ideal candidate to integrate Spring domain object security, and it's on the todo list.
* Microservices?  Microservices are of growing interest in the software industry. As such, I'm toying with the idea of turning the JDBC backend into some kind of microservices architecture using Spring Boot, even though this particular application does not warrant it.  Thoughts?  Good idea?  Bad idea?
* Continuous Integration.  For now, it's just a demonstration of an application, not of the full development experience.  However, I may add this assuming I identify appropriate places to do this in a public environment.

## What This Project Does Not Demonstrate

* Apache POI.  Yes, this project does use Apache POI, but it was included to make the application more useful to the end user, not in an attempt to demonstrate anything by it.
* Spring Boot. (Unless I do the microservices thing.)  I intentionally did not want some of the auto-configuration that comes with Spring Boot while I was developing this application.  That should not lead to any presumption that I do not find Spring Boot important or that I have no knowledge or experience with it.
* JavaScript frameworks like Angular, Vue, and React.  It wasn't the focus of the project.  But if you would like to see this in one of my projects, please feel free to make a request.

## The Test Backend

If you are curious what I am running this application on, I am currently utilizing the Payara 5 application server, which is based on Glassfish, with a MySQL database.  The data source and connection pool are configured through Payara, and I currently run the application using a self-signed certificate.  For AWS cloud storage, I currently use a free-tier AWS account on a test profile set up with a limited privilege user that is utilized by the application.