# Authentication

Drop Project requires authentication for every operation, relying on [Spring Security](https://spring.io/projects/spring-security). Out of the box, it provides a simple [In-memory authentication](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#jc-authentication-inmemory) scheme (default) and an [oauth2](https://spring.io/guides/tutorials/spring-boot-oauth2/) scheme (activated through the spring profile "oauth2"). 

## In-memory authentication 

It comes by default with 3 configured users (one for each role).

You can easily change/add users by providing a users.csv, accessible through the classpath. That file must follow this format:

     username;password;roles  
     student1;123;STUDENT  
     teacher1;123;TEACHER  
     admin;123;TEACHER,DROP_PROJECT_ADMIN

## oauth2 authentication

This authentication scheme allows you to redirect your users (students, teachers) to an external authentication provider that is compliant with oauth2 such as github, facebook or twitter. To activate this scheme, just launch the server with `-Dspring.profiles.active=oauth2` but first you have to setup some properties in drop-project-oauth2.properties. Here's an example for github:

    spring.security.oauth2.client.registration.github.client-id=xxx
    spring.security.oauth2.client.registration.github.client-secret=xxxxx`

These properties are documented in the official documentation page for Spring Security Oauth2 (see https://docs.spring.io/spring-security-oauth2-boot/docs/current/reference/htmlsingle/#common-application-properties)

To get the client id and client secret you must register an oauth application in github:
* Go to https://github.com/settings/developers > New OAuth App
* Enter the following information
  * Application name: Drop Project
  * Homepage URL: http://localhost:8080 (replace with the server where you installed)
  * Authorization callback URL: http://localhost:8080/login/oauth2/code/github (replace with the server where you installed)
* Github will then generate a client id and a client secret

Since oauth2 doesn't provide information about the roles of each user, you can provide a classpath accessible oauth-roles.csv with the following format:
     
    login;role
    user1;ROLE_TEACHER
    user2;ROLE_DROP_PROJECT_ADMIN,ROLE_TEACHER

Where "login" is the name of the attribute associated with the user through the user info endpoint.

## Other authentication schemes

There are the easiest way of configuring authentication, but since it uses Spring Security, it is easy to provide another authentication scheme such as [Database](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#jc-authentication-jdbc) or [LDAP](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#ldap-authentication).

# Authorization

There are only 3 roles in Drop Project: STUDENT, TEACHER and DROP_PROJECT_ADMIN. Generally speaking, users with the TEACHER role can create and manage assignments, users with the STUDENT role can make submissions to assignments and users with the DROP_PROJECT_ADMIN role can perform general administration operations such as file cleanup.

Notice that teachers can define a while-list of students for each assignment, as well as as white-list of teachers that can also manage that assignment. 

