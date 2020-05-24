# PMDB - Personal Movie Database

PMDB started as an educational project to refresh and refine some of my Java web developer skills while on furlough due to the COVID-19 crisis.  When in the enterprise big-business world, you often end up spending a lot of time on business needs, and not a lot of time on core Java technologies.  This period of time serves an an opportunity to focus more on core Java technology skills and becoming more familiar with popular frameworks I might not get to work on while on the job.

From a user perspective, PMDB provides a way to create a lists of movies which can be tagged with any number of attributes.  Those lists can be searched, shared with other users, and associated and populated from movies listed on the Internet Movie Database (IMDb).  Theses lists can be imported and exported from and to MS Excel files, and if so desired, stored by PMDB on the Amazon Web Services (AWS) cloud.  Whether you are out, unsure if that movie on sale is already in your movie cabinet, or want a friend to be able to see what movies you have, the Personal Movie Database provides you web based mobile friendly access to your movies (assuming you keep it up to date).  

PMDB is still a work in progress.  While functional, it is still under development and requires far more QA before opening it up to the public.  A production version of it is therefore not available to the public, but private demonstrations can be arranged.

This project is not affiliated with the Internet Movie Database (IMDb) nor the Open Movie Database (OMDb).

## Screenshots

Home page where you can view, sort, and search one of your movie collections:
![pmdb-movie-list](https://user-images.githubusercontent.com/33606130/82614157-bd303000-9b8c-11ea-8477-7618da611bf9.png)

IMDB Search page where you can find and add movies to your movie collection:
![pmdb-imdb-search](https://user-images.githubusercontent.com/33606130/82402756-d5843b80-9a22-11ea-8e1b-69ede3f4906c.png)

Manage Collections page, where you can see what movie collections you have access to and share your collections with others:
![pmdb-manage-collections](https://user-images.githubusercontent.com/33606130/82403188-da95ba80-9a23-11ea-8e78-93da28a6013a.png)

## Core Technologies

* Spring MVC and Spring Security:  First and foremost, PMDB is a Spring MVC web application using basic role based security, and utilizes JavaConfig for full configuration (no XML configuration files). I purposely chose not to use Spring Boot, despite Spring Boot being a hot and popular technology; Spring Boot has a lot of advanced auto-configuration built into it, but as this project was an educational and professional development project, I wanted more exposure to the application configuration than I would have gotten with Spring Boot.
* Thymeleaf: Thymeleaf is a modern Java template engine that helps keep code separated from design, allowing for better collaboration between application developers and front end designers.
* Bootstrap with JQuery: While Thymeleaf handles getting data to the page and laying it out for the user, Bootstrap provides good modern styling of the content, while JQuery provides advanced scripting for dynamic content, AJAX calls, dialog boxes, and more.
* Jersey for REST web services: This project wouldn't be complete without at least one web service. The IMDB RapidAPI web service has been integrated into PMDB to provide a way to search the IMDB and add movies to your movie collections by populating new entries with data from the IMDB.
* Amazon Web Services (AWS): With the popularity of AWS right now, it seemed worthwhile to include AWS in some way into PMDB.  I therefore chose to provide the option for users to store their movie collections on the AWS cloud using AWS DynamoDB.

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