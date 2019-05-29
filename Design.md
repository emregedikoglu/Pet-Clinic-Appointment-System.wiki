# Pet Clinic Appointment System
## Group Name:
Cankaya Software Surfers
## Team Members:
Emre Gedikoğlu, Hasan Batuhan Hasanoğlu, Damla Yıldırım, Berkcan Çelik
## Table of Contents:
* [Vision Statement](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#vision-statement)
* [Feature List](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#feature-list)
* [Domain Analysis](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#domain-analysis)
* [UML Use Case Diagram](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#uml-use-case-diagram)
* [UI Sketches](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#ui-sketches)
* [Key Use Cases](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#key-use-cases)
* [UML Class Diagram](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/wiki/Design#uml-class-diagram)
* [Architecture](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Design/_edit#architecture)
## Vision Statement:
 Our aim in this project is to help helpless pets with an appointment system. Pet owners are able to register to this system. And after they logged in to the system they can add their pets. Whenever users want to take an appointment for their pets they can create an appointment by choosing a date and pet name. Also, vets are able to access appointments which are waiting. By this system pet owner are not going to wait in veterinary medicine anymore. 
## Feature List:
* The main feature of the project is to create appointments for users' pets in veterinary medicine and simple accessibility of appointments for vets. Our algorithms are;
    1. Add Pet
    2. Create Appointments For pets
    3. List Appointments For Vet
* Users can register as a pet owner to create new appointments 
* Users can access available appointment times.
* Vet can access all appointments.
* Vet can access pet information.
* Over-dated appointments are deleted automatically.
## Domain Analysis:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Domain%20Analysis.jpg)
## UML Use Case Diagram:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Use%20Case%20Diagram%20Profile%20Management.jpg)

![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/Use%20Case%20Diagram%20Appointment%20System.jpg)
## UI Sketches:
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
## Key Use Cases:
###  User Log In/Register:
1. A user presses the register button
2. A user enters information and sets a password
3. The user logs in as a pet owner via role selector
4. The user redirects to the homepage via a browser
5. Each user are able to access different types of data
###  Adding Pets For Pet Owners:
1. The user type pet owner presses to button add pet from their own homepage
2. Browser redirects to the pet adding a page which contains pet information entering an area
3. The user enters his/her pet's information
4. User presses add button
5. Pet is now added to pettable 
###  Creating Appointment For Pet Owners:
1. To create an appointment, users need to already add a pet
2. The system wants a user to select an added pet by that user
3. User can select an available appointment date from a drop-down text field
4. After selecting a date, user have to press create button to save and reserve that date for an appointment
5. Also, pet owners are able to see their appointments by the see appointments button
###  Viewing Appointments By Veterinary:
1. Requires to log in as user type vet
2. Vet's homepage contains a view appointments button
3. By pressing view appointments button, vets are able to see all appointments which pet owners reserve
4. Vets can see their free and busy time via that table

## UML Class Diagram:
![](https://github.com/emregedikoglu/Pet-Clinic-Appointment-System/blob/master/UML/UML%20CLASS%20DIAGRAM.jpg)
## Architecture:
Pet clinic appointment system is a web project. In developing this web project, we will use Java as a software language. We will develop our project using MVC architecture. For this reason, we will use Spring Framework which is compatible with Java.

* Backend: Java, Spring Framework

* Frontend: JSP, Javascript, HTML5, CSS3

* Database: MySQL
 
