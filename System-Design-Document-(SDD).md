
# 1. Introduction

## i. Purpose of the system

The aim of this document is; delineate the project which called a Pet Clinic Appointment System. We do a site for pet owners who want to make an appointment with their pets and for a vet who wants to see their appointment.

## ii. Design goals

In our project, our goals are to design an appointment system who wants to easier take an appointment for pets. We will use the .com domain and we will take one admin who controls our system regularly so our system is a low-cost system. Admin must be check system regularly and fix if there is a problem in our system, for example, unexpected crashes and interruptions. We will add our codes in our Github page and we will prepare the documentation for who wants to understand our system.

## iii. Definitions, acronyms, and abbreviations

MVC: Model View Controller is for making the understanding and looking basic and useful for the future.

IDE: An integrated development environment (IDE) is a software suite that consolidates the basic tools required to write and test software.

## iv. References

* [MySql](https://www.mysql.com/) 

* [Spring Tool Suite IDE](https://spring.io/tools3/sts/all)

* [Spring Framework](https://spring.io)

* [Java Programming Language](https://www.java.com/tr/download/)

* [Udemy](https://www.udemy.com)

* [Stack Overflow](https://stackoverflow.com/)

## v. Overview

We will apply the appointment system for pet clinics. Users will log in to the page and become a member. Once the transaction is completed, they will be able to make an appointment by selecting the date and time of the appointment. In addition, vets will be able to see waiting appointments.

# 2. Current software architecture

## Introduction

Pet Clinic Appointment System is an open source project implementing for a pet appointment. It is designed to be served from the Database.

## Philosophy

Since Pet Clinic Appointment System is an open source project and the software runs under a Java license building bricks from bottom to top rely on open source software, tools, services, methodologies, and techniques. We try to use open source standards as much as possible to the benefit of the open source community and its members. 

This page provides information about the server-side and client-side software stacks used and the various concepts, like for instance authentication or security in general.

## Overview

The general architecture of the Pet Clinic Appointment System monitors a client-server approach. The backend provides service through Java and Spring Framework. The frontend (client) is based on HTML5, CSS3, and Javascript using JSP.

The decision to use the Spring Framework on the server is well thought out and selected to use Java on the server side.

We also use data access methods using JPA Hibernate and use MySQL database. Integrating MySQL into the Spring Framework is easy with JPA Hibernate.

The multilingual feature is supported by translations and services made through the database and appropriate backend services. Local settlements support the well established Java libraries.

## The Backend
## i. Database server

Since the appointment system like Pet Clinical Appointment System is a data-centric application, we have decided to use a relational database at the back. MySQL is used as permanent storage on the back side. It is widely used in the open source software field. It's been around for a while and it's stable and reliable.

## Database Diagram:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/DataBaseDiagram.jpg)

## ii. Web server

The Apache Server in the Spring Framework is used to serve HTTP Requests over the network (Internet). Served paths include the server version to allow customers/users to seamlessly switch between versions, allowing different versions of the server to run at the same time.

## iii. Security

In our project, we used Spring Security which is fully compatible with the Spring Framework. A user agent makes a source origin HTTP request when it requests a resource from a different domain, protocol, or port than the source of the current document.

## iv. Authentication

Authentication is performed using jdbcAuthentication. ... /register and ... /login, when successfully validated, returns an authentication object that must provide each http request in the authorization section of the header.

Passwords are summarized and compared using the well known and widely accepted bcrypt library.

## The Frontend

## i. Frontend development technology

Website development is based on JSP. JSP allows the development of web pages with java using HTML5, CSS3 and Javascript. It is believed to have a less steep learning curve and less complexity.

## ii. Design paradigm

Pet Clinic Appointment System by design uses CSS3. Hence, style options can simply be changed by changing the according style sheets.

# 3. Proposed software architecture

## i. Overview

Any operating system and any browser that owns internet connection are able to run the system.

## ii. Subsystem decomposition

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/ComponentDiagram.jpg)

## iii. Hardware/software mapping
 
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Deployment_Diagram.jpg)

## iv. Persistent data management

Defining permanent objects:
The veterinary appointment system deals with two sets of objects that must be stored. Includes first set objects
Veterinary appointment system organization subsystems created and accessed by
the first set of objects is well defined and will not change much over its lifetime.
 The second set of objects is specific to each case and is defined by the system.
 Therefore, we decided to manage the first set of permanent objects with the veterinary appointment system Storage.
It allows the veterinary appointment system's subsystem and system developers to decide how to manage the system state within.
 The persistent objects of each system are then accessed
we will design the interface using the JSP interface.

Choosing a storage strategy:
Choosing a permanent storage strategy during system design allows us to deal with storage problems.
For issues related to storage management such as concurrency control and crash recovery
for example, many database management systems allow simultaneous querying and operation
mechanisms of data integrity.
Our highest priority design goal in the Pet Appointment System is to minimize operating costs, so we first
use flat files for storage. Because such a system can be easily installed
database management system to configure or manage. There are dozens of users and more than one veterinarian in our system.
We choose a mixed strategy to fulfill both goals. Storage subsystem
it provides an abstract interface that provides both a flat file and a relational database. The Pet Appointment System operator cannot change strategies in the field of runtime, but during the reconstruction of the system, the permanent objects can convert from plain files to the database and return. This will increase the cost of developing the Pet Appointment System, but more flexibility to the Pet Appointment System Operator. To reduce the risk of development, the first prototype Pet Appointment site will use only plain files. Pet Appointment System developers and system storage issues will be discussed separately.






## v. Access control and security

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Access_Matrix.jpg)

## vi. Global software control

External control flow (between subsystems)

• Control flow is distributed within the MVC system. This means that there is no
central control instance, but

• each service has its own control flow.

• There is a dispatcher (”Service Manager”) coordinating communication between processes needs and abilities between single services.

• The services use asynchronous callbacks to communicate with each other.

• Concurrent control

• Service Manager

The MVC service manager handles communication between single services abilities and needs of the services. Failure of one service must not affect the service manager and the other services.

• Multithreading

The service manager uses threads so that a large number of services is able to use the
service manager simultaneously. The service manager also handles asynchronous events
within the system.

• Callbacks Between Subsystems 

The MVC service manager uses asynchronous callbacks for interprocess communication.

• Internal control 

• Callbacks Between Subsystems

Like the MVC service manager, the services use asynchronous callbacks for interprocess communication. Every single service uses internal methods to notify the other subsystems of its own status, its needs, and abilities.

• Avoiding Deadlocks

Callbacks must not block the caller. So only status information is updated in the callee.
All other internal work within a single service must be done by other worker threads.

• Worker Threads for Each Service

Each service has its own thread for communication, which communicates with the service
manager and other services.

## vii. Boundary conditions
Identifying Boundary Conditions
During this activity administrator use cases.
Appointment pet clinic system, the life of the persistent objects time-consuming.

Use case boundary:
Admin can reach login, register, and exit in use case diagram boundary profile management.

Registered user can reach login and exit in use case diagram boundary profile management.

User can reach register and exit in use case diagram boundary profile management.

* Admin is able to reach everything(all use case) in use case diagram boundary pet clinic appointment system.
* Vet user can reach the view of all appointments in use case diagram boundary pet clinic appointment system.
* Owner user can reach add an appointment, view appointments to x-user, view pets, add a pet, delete pet, and update pet in use case diagram boundary pet clinic appointment system.

# 4. Subsystem services

A subsystem is a service provider that performs one function or many functions but does nothing until it is requested. As Pet Appointment system has multiple subsystems they all have their own tasks. The view is the part for user's interfaces. Each user has their unique home pages and their accessibility of data and functions are also unique. Each function extends to its own controller subsystem to execute its task. Also, controllers extend to another subsystem model to make the progress fluent. The model extends to the Data Access Object to use the database tasks. None of them can be done without subsystems.

## Glossary

Java: Programming language

Spring Framework: Web devolopment environment

Mysql: Database

Spring Tool Suite: The development of the Project IDE

Admin: User with access to all pages in the system

Pet Owner Users: Pet owners registered in the system

Vet Users: Veterinarians registered in the system



