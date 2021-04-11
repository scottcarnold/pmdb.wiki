# Project Summary

As a precursor to the Microservices Companion Project, and as an opportunity to include a reactive Single Page Application (SPA), I will be developing a new version of the PMDB application that separates the front end from the back end services.  This will allow for the development of a new independent front end, for which I will be using Angular, and a new independent services back end.  To reduce complexity and limit the amount of content that I do not have a lot of experience with yet, initially the back end will be a single Spring REST services application.  But it should be possible to swap this back end services component out for microservices when I am ready to tackle that piece.

To accomplish all of this in a full application with authentication and authorization, I will be using a variation of the gateway approach as described in later sections of the [Spring tutorial on Spring security and Angular](https://spring.io/guides/tutorials/spring-security-and-angular-js/).  This will result three separate components: the gateway, the UI, and the back end services, all sharing session data using Spring Session.  All of these components will be wrapped as Spring Boot applications (in the case of the UI, Spring Boot serves only as an execution container and a means to access the user session).

# The Gateway

The Gateway is solely there to handle authentication.  It will be a Spring Boot application with a small Angular application just there to provide a login screen.  Using Angular for the login will keep some consistency across the project as a whole, as I will be using Angular for the UI.

# The UI

The UI will be an Angular application wrapped in Spring Boot for execution and for accessing user session data.  The choice of Angular over other option such as React or Vue was chosen for personal practical purposes.  At my job at the time of this writing, I expect to be using Angular for some development.  Therefore, to avoid having to keep multiple frameworks straight in the limited real estate my brain has available, I will be using Angular for this project as well.
  
# The Back End Services

The back end will initially be a Spring Boot application with REST controllers to provide access to the back end PMDB data.  In the future, time and ambition permitting, I will later swap this out for a different back end using Spring Boot and microservices.  Both options should interface with the rest of the architecture without too much trouble.

# User Session

User session information will be stored with Spring Session.  Session data will be stored using a JDBC configuration with a MySQL database I already have running to store all of the PMDB application data.  If you read through some of the Spring Security and Angular tutorial and are somewhat familiar with [Spring Session configuration options](https://docs.spring.io/spring-boot/docs/2.1.18.RELEASE/reference/html/boot-features-session.html), you may ask "Wait a minute, you have a reactive front end UI with Angular; aren't you limited to either a Redis or MongoDB configuration?".  This would normally be true, but since the pattern I'm following runs Angular wrapped in Spring Boot, I should be able to use the servlet-based options to access the session data.  Why not just use Redis like the Spring Security and Angular tutorial?  This is largely just due to the hardware and environments I currently have available to me, which is currently limited to Windows-based operating systems, and you can't use Redis on Windows. 