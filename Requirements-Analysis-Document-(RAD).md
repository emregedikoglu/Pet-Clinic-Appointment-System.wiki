
# 1. Introduction

## i. Purpose of the system

The aim of this document is; delineate the project which called a Pet Clinic Appointment System. We do a site for pet owners who want to make an appointment with their pets and for  vet who wants to see their appointment.

## ii. The scope of the system

We aim to ensure those pet owners to do not wait in pet clinics and can make appointments easily. On the other hand, we provide to see waiting appointments for vets. Our pet owners who want to make an appointment and our vets who want to see their appointments will benefit from the system. Our goal is to create a system that helps to establish more clear and comprehensive communication between vets and pet owners. We use Java programming language in our project. We are implementing our project using the Spring Framework and MySQL. Spring framework will allow us to create a web project with MVC architecture using java language. There are three types of users: admin, pet owner, and vet. Pet owner refers to the pet owner registered in the system. The pet owner can register directly to the system and at the end of this process becomes a registered user. Pet owners can enter the program with the password they create. The admin can access all pages in the system. The pet owner can select an active date and pet and make an appointment from the system. The pet owner can display a list of appointments that have been received. The veterinarian can display a list of all appointments registered in the system. Users can log out of the system.

## iii. Objectives and success criteria of the project

 By creating a pet appointment system our objective is making a simple and user-friendly system that pet owners can add their pets and take appointments from vets and also vets can easily view all appointments with several clicks. Our success criteria is a fluently and fully functional appointment creator for pet-owners.

## iv. Definitions, acronyms, and abbreviations

MVC: Model View Controller is for making the understanding and looking basic and useful for the future.

IDE: An integrated development environment (IDE) is a software suite that consolidates basic tools required to write and test software.

## v.References

* [MySql](https://www.mysql.com/) 

* [Spring Tool Suite IDE](https://spring.io/tools3/sts/all)

* [Spring Framework](https://spring.io)

* [Java Programming Language](https://www.java.com/tr/download/)

* [Udemy](https://www.udemy.com)

* [Stack Overflow](https://stackoverflow.com/)

## vi.Overview

We will apply the appointment system for pet clinics. Users will log in to the page and become a member. Once the transaction is completed, they will be able to make an appointment by selecting the date and time of the appointment. In addition, vets will be able to see waiting appointments.

# 2.Current system

Java, spring framework and MySQL are all connected during creating our system.

# 3.Proposed system

## i.Overview

Any operating system and any browser that owns internet connection are able to run the system.

## ii.Functional requirements

###  User Log In/Register:
1. A user presses the register button
2. A user enters information and sets a password
3. The user logs in as a pet owner via role selector
4. The user redirects to the homepage via browser
5. Each user are able to access different types of data
###  Adding Pets For Pet Owners:
1. The user type pet owner presses to button add pet from their own homepage
2. Browser redirects to the pet adding a page which contains pet information entering the area
3. A user enters his/her pet's information
4. User presses add button
5. Pet is now added to pet table 
###  Creating Appointment For Pet Owners:
1. To create an appointment, users need to already add a pet
2. The system wants the user to select an added pet by that user
3. A user can select an available appointment date from a drop down text field
4. After selecting a date, user have to press create the button to save and reserve that date for appointment
5. Also, pet owners are able to see their appointments by the see appointments button
###  Viewing Appointments By Vet:
1. Requires to log in as user type vet
2. Vet's homepage contains a view appointments button
3. By pressing view appointments button, vets are able to see all appointments which pet owners reserve
4. Vets can see their free and busy time via that table

## iii.Non functional requirements
 
### a.Usability

1. After login, the user can make an appointment based on the criteria set by the admin and look at the appointment date.
2. The appointments can be displayed in list format.
3. Exit to exit the system is sufficient.

### b.Reliability

 Appointment system has own security system for users which does not allow access of other users information and other owners pets.

### c.Performance

There is no problem in performance. Our minimum requirement is a standard computer with electrical and internet connection.

### d.Supportability

Our system supports any browser and device with an internet connection.

### e.Implementation

In our project, we use java and spring framework with MySQL database system.

### f.Interface

 The interface is working in all browsers and they are different for each user like vet and pet owner.

### g.Packaging

 Our system is accessible via all browsers and all systems which have an internet connection.

### h.Legal

Ownership and idea are specific for us except frameworks.

## iv.System models
 
### a.Scenarios

1.Pet owners or vets can register by specifying email and password.

2.Pet owners or vets can be login when entered their email and password.

3.When the registered pet owner pressed on the "Get Appointment", system shows suitable dates for the appointment.

4.Pet owner, selects the date of appointment and the pet of their own. After that, pressed "Get Appointment" button for the appointment.

5.Pet owners can see their appointments after pressed on the "My Appointments" button.

6.Vets can see all appointments when the pressed "All Appointments" button.

7.Vets or pet owners pressed the "Log out" button for exit the system.

### b.Use case model

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Use%20Case%20Diagram%20Appointment%20System.jpg)

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Use%20Case%20Diagram%20Profile%20Management.jpg)

### c.Object model

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/UML%20CLASS%20DIAGRAM.jpg)

### d.Dynamic model
### State Chart:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Dynamic%20Model.png)
### Get Appointment For User Sequence Diagram:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/UserSequenceDiagram.jpeg)

### List All Appointments For Vet Sequence Diagram:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/VetSequenceDiagram.jpg)

### e.User interface—navigational paths and screen mock-ups

### Login Page:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/Log%C4%B1n.jpg)
### Register Page:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/Reg%C4%B1ster.jpg)
### Home Page:
Home page is the page where the pet owner users are redirected to the system after login.

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/HomePage.jpg)
### My Pets Page:
My pets page is the page where the pet owner users can view the pets they have saved in the system.

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/MyPets.jpg)
### My Appointments Page:
My appointments page is the page where the pet owner users can view the appointments they have saved in the system.

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/MyAppo%C4%B1ntments.jpg)
### Get Appointment Page:
Get appointment page is the page where the pet owner users can request an appointment from the system.

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/GetAppo%C4%B1ntment.jpg)
### All Appointments Page:
The all appointments page is the page where vet users view all appointments in the system.

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UI%20Sketches/AllAppo%C4%B1nt.jpg)

## 4.Glossary

Java: Programming language

Spring Framework: Web devolopment environment

Mysql: Database

Spring Tool Suite: The development of the Project IDE

Admin: User with access to all pages in the system

Pet Owner Users: Pet owners registered in the system

Vet Users: Veterinarians registered in the system



