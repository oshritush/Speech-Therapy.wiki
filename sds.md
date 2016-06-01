# SDS - Software Design Specification
The SDS document is the guideline for the implementation of our product. This document will serve us during the process of implementing software solutions to the up-coming problems in this software project.

## Document Goals


* According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.

* On this page we'll describe the structure of the project, the classes and the "basic" pages of the system itself (Employee(Speech Therapist) page, Manager page).

* On the class diagram we'll describe the classes and the connection between them.

The main goals of these design pages are:

a. Preparation for the realization of our software.

b. Help us to split the tasks of the implementation between team members.

c. Checking correctness of software design.

### Main Product Features
This document purpose is to design the implementation of "Speech Therapy" in terms of architecture and data storage.


## UML Diagrams

### Deployment Diagrams
![](https://github.com/oshritush/Speech-Therapy/blob/master/img/Deployment.png)

### CRC Cards 
![](https://github.com/oshritush/Speech-Therapy/blob/master/img/CRC%20%26%26%20Diagram.png)

### Class Diagrams


![](https://github.com/oshritush/Speech-Therapy/blob/master/img/Class%20Diagram.png)

### Behaviour : Sequence and/or State Diagrams

![](https://github.com/oshritush/Speech-Therapy/blob/master/img/sequence%20Diagram.png)


### Persistence

We check for a good database which will serve us in a best way:

* **Speech Therapist**
* **Report** All the report will be saved.

### Non-functional Requirements

* The Sign-up\Login system will provide a layer of protections to users' sensitive information.

### Initial Test Plan
* Add login
* After saving report, the report will be send to the DB.

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]

## UML Modeling

### Deployment Diagrams

We must in this app browser to login. we divide the server to web application and database. 
All login check un the database.

### CRC Cards & Class Diagrams

We have some fanction that component all the site.

### Behaviour : Sequence and/or State Diagrams

The client (Speech Therapist or manager) enter to the site.
he must login. His name and password will be checked with database.

### Initial Test Plan (optional)
We check ourselves by putting a name in the database and then check the login page.