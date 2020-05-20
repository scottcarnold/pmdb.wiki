# PMDB - Personal Movie Database

PMDB started as an educational project to refresh and refine some of my Java web developer skills while on furlough due to the COVID-19 crisis.  When in the enterprise big-business world, you often end up spending a lot of time on business needs, and not a lot of time on core Java technologies.  This period of time serves an an opportunity to focus more on core Java technology skills and becoming more familiar with popular frameworks I might not get to work on while on the job.

From a user perspective, PMDB provides a way to create a lists of movies which can be tagged with any number of attributes.  Those lists can be searched, shared with other users, and associated and populated from movies listed on the Internet Movie Database (IMDb).  Theses lists can be imported and exported from and to MS Excel files, and if so desired, stored by PMDB on the Amazon Web Services (AWS) cloud.  Whether you are out, unsure if that movie on sale is already in your movie cabinet, or want a friend to be able to see what movies you have, the Personal Movie Database provides you web based mobile friendly access to your movies (assuming you keep it up to date).  

PMDB is still a work in progress.  While functional, it is still under development and requires far more QA before opening it up to the public.  A production version of it is therefore not available to the public, but private demonstrations can be arranged.

This project is not affiliated with the Internet Movie Database (IMDb) nor the Open Movie Database (OMDb).

## Screenshots

Home page where you can view, sort, and search one of your movie collections:
![pmdb-movie-list](https://user-images.githubusercontent.com/33606130/82402710-c0a7a800-9a22-11ea-93ff-0256f9cbd12f.png)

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