# Authentication

Drop Project requires authentication for every operation, relying on [Spring Security](https://spring.io/projects/spring-security). Out of the box, it provides a simple [In-memory authentication](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#jc-authentication-inmemory) scheme with 3 default users (one for each role).

You can easily change/add users by providing a users.csv, accessible through the classpath. That file must follow this format:
`username;password;roles
student1;123;STUDENT
teacher1;123;TEACHER
admin;123;TEACHER,DROP_PROJECT_ADMIN`

This is the easiest way of configuring authentication, but since it uses Spring Security, it is easy to provide another authentication scheme such as [Database](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#jc-authentication-jdbc) or [LDAP](https://docs.spring.io/spring-security/site/docs/current/reference/html/jc.html#ldap-authentication).

# Authorization

There are only 3 roles in Drop Project: STUDENT, TEACHER and DROP_PROJECT_ADMIN. Generally speaking, users with the TEACHER role can create and manage assignments, users with the STUDENT role can make submissions to assignments and users with the DROP_PROJECT_ADMIN role can perform general administration operations such as file cleanup.

Notice that teachers can define a while-list of students for each assignment, as well as as white-list of teachers that can also manage that assignment. 

