
# 1. Introduction

## i. Purpose of the system

The aim of this document is; delineate the project which called a Pet Clinic Appointment System. We do a site for pet owners who want to make an appointment with their pets and for  vet who wants to see their appointment.

## ii. Design goals

In our project, our goals is design a appointment System who wants to easier take a appointment for pets. We will use .com domain and we will take one admin who controls our system regularly so our system be low cost system. Admin must be check system regularly and fix if there is a problem in our system for example unexpected crashes and interruptions. We will add our codes in our Github page and we will prepare the documentation for who wants to understand our system.

## iii. Definitions, acronyms, and abbreviations

MVC: Model View Controller is for making the understanding and looking basic and useful for the future.

IDE: An integrated development environment (IDE) is a software suite that consolidates basic tools required to write and test software.

## iv.References

* [MySql](https://www.mysql.com/) 

* [Spring Tool Suite IDE](https://spring.io/tools3/sts/all)

* [Spring Framework](https://spring.io)

* [Java Programming Language](https://www.java.com/tr/download/)

* [Udemy](https://www.udemy.com)

* [Stack Overflow](https://stackoverflow.com/)

## v.Overview

We will apply the appointment system for pet clinics. Users will log in to the page and become a member. Once the transaction is completed, they will be able to make an appointment by selecting the date and time of the appointment. In addition, vets will be able to see waiting appointments.

# 2.Current software architecture



# 3.Proposed software architecture

## i.Overview



## ii.Subsystem decomposition



## iii.Hardware/software mapping
 


## iv.Persistent data management

 Identifying persistent objects:
ARENA deals with two sets of objects that need to be stored. Includes first set objects
Veterinary appointment system organization subsystems created and accessed by
the first set of objects is well defined and will not change much over its lifetime.
ARENA. The second set of objects is specific to each case and is defined by the system.
 So we decided to manage the first set of persistent objects with ArenaStorage
ARENA's subsystem and system allows developers to decide how to manage their system state.
 The persistent objects of each system are then accessed
We will design the interface using the JSP interface.

A storage technology:
System design security is a permanent storage technology that allows us to deal with storage problems.
For management management related issues such as concurrency control and deadlock security.
password generation, management management system allows simultaneous querying and processing
mechanisms of data integrity.
Our highest priority design target in ARENA is to minimize operating costs, so we first
think flat devices for storage. Such a system can be installed
management management system to configure or redirect. There are dozens of users and more than one veterinarian in our system.
We can change both targets, let's choose a mixed target. Storage subsystem
A flat file. Both relational. ArenaOperator can not change the technology options, the runtime, but permanent system before the files can be connected by moving back and can be set back. This will increase ARENA's cost of development, but more flexibility to ArenaOperator. For tools indicating development risks, the first prototype ARENA will use only flat files. A second prototype database is independent API users.
Veterinary appointment system developers and system security issues will be discussed separately.





## v.Access control and security



## vi.Global software control



## vii.Boundary conditions
# 4.Subsystem services

## Glossary

Java: Programming language

Spring Framework: Web devolopment environment

Mysql: Database

Spring Tool Suite: The development of the Project IDE

Admin: User with access to all pages in the system

Pet Owner Users: Pet owners registered in the system

Vet Users: Veterinarians registered in the system



