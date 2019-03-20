# Pet Clinic Appointment System
## Group Name:
Cankaya Software Surfers
## Team Members:
Emre Gedikoğlu, Hasan Batuhan Hasanoğlu, Damla Yıldırım, Berkcan Çelik
## Table of Contents:
* [Vision Statement](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#vision-statement)
* [Feature List](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#feature-list)
* [Domain Analysis](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#domain-analysis)
* [UML Use Case Diagram](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#uml-use-case-diagram)
* [UI Sketches](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#ui-sketches)
* [Key Use Cases](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#key-use-cases)
* [Architecture](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#architecture)
## Vision Statement:
 Our aim in this project is to help helpless pets with an appointment system. Pet owners are able to register to this system. And after they logged in to the system they can add their pets. Whenever users want to take an appointment for their pets they can create an appointment by choosing a date and pet name. Also, vets are able to access appointments which are waiting. By this system pet owners are not going to wait in veterinary medicine anymore. 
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
![](https://lh6.googleusercontent.com/BPHgrsSLS4LeGJ1YhagJha4VamD0DJYLXvRRAC6LcK-YxY4pIqjpTf49goybU-qUwkuKPlC0Sh3ORXsh8QSjoRRwFdYuSS5mzMFufaQXrR13aIcx19ex_PC2cFuinoH4RFew_GKG)
## UML Use Case Diagram:
![](https://lh6.googleusercontent.com/-lxagXP0MhmFNxqYgM3i-BOLXY2-9r4zEE5XNGA1cYtX726MLnGaJqFOZnfp_Jcr90yr8H2DMxQ6_R3dlKH9Ql6dG1YNXofHqjz757G9f3PmgzNHtQiC7iVw5VluOXpvmfG5vUk0)

![](https://lh4.googleusercontent.com/G5yvR6rKj-i0-YZxhWO3WA5cKbQenGtFq4YFBaCvokSVqR9xNWM3mH-_YKIBD2F3pXOqOaqu7QDjLf97BGaFsbBNKSPULU1mMuJi-NzXb3pjEsHymfL_VB_2FxxxxeGI1FTcibme)
## UI Sketches:
### Login Page:
![](https://lh6.googleusercontent.com/KLbgnKDg772AV571XbpqQNUcgOW21jHyC64EUmM7TLW3kTTzEUFsIOoYbBmOnMTOAgeTpO6y6U69AgiZHOqN2r1bHL6_9RO2u370kA7i=s911)
### Register Page:
![](https://lh5.googleusercontent.com/Qy44AuliD-FAc3OTG8c12wCbcmFHWesMxLPRiE-bqAhxvUEkC1JgPdlRmSRk1PGef2DPmH09b79C63Qwzkjvi255zMNx6NrCjqAxXvNR=s911)
### Home Page:
Home page is the page where the pet owner users are redirected to the system after login.

![](https://lh6.googleusercontent.com/zkZvFM5TtdlvinmjgkjkrxU5zZRzS5tJTIooopJmdo949nxoWfUNDvniA5sXVezcp3R5kI1F0HYZs8tUywkjkbM-CLzdcl4WjNZm9KFp=s912)
### My Pets Page:
My pets page is the page where the pet owner users can view the pets they have saved in the system.

![](https://lh3.googleusercontent.com/KvGnigG3MPIfwRTu12OWsvS8TOr138qPobxCiJfLj_lExjtEGJw4XYbc0JlSpc4Z07ge6-HG9t6TjxvaAKMl3PialhGeVuyt6si-jDQ2=s1138)
### My Appointments Page:
My appointments page is the page where the pet owner users can view the appointments they have saved in the system.

![](https://lh3.googleusercontent.com/DJYHImgojaHitPKQqA_k2oYMHfHQSjc7DLowg2Fde4-eU5UbgxK0UaTEEuhI8t5srVJgYSa24u5NgrnAZrTGitC6skcNQ_N1uISuNpxb=s1139)
### Get Appointment Page:
Get appointment page is the page where the pet owner users can request an appointment from the system.

![](https://lh6.googleusercontent.com/KaqFWV48IYZ2jPXbQkszflvsDBp7F9ACLHx5dOG0QMgwX0z7buVpBadOyu-4WKt0ScfSlz7TFFf2L-FghW_WP_5C7pdCNMHKLJI2FvdY=s1139)
### All Appointments Page:
The all appointments page is the page where vet users view all appointments in the system.

![](https://lh4.googleusercontent.com/kJGaE2JOpV1yaXh_rChpVrnzFuWlC9XNrKxOHYuxKBC9pNwk-3F19ir1uyDfdoYuVhCCc-YbUjI64_SSibG3fqxSYeXBDHkNam2fGPNY=s1137)
## Key Use Cases:
###  User Log In/Register:
1. A user presses the register button
2. A user enters information and sets a password
3. The user logs in as a pet owner via role selector
4. The user redirects to the homepage via browser
5. Each user are able to access different types of data
###  Adding Pets For Pet Owners:
1. The user type pet owner presses to button add pet from their own homepage
2. Browser redirects to the pet adding page which contains pet information entering area
3. User enters his/her pet's information
4. User presses add button
5. Pet is now added to pet table 
###  Creating Appointment For Pet Owners:
1. To create an appointment, users need to already added a pet
2. System wants user to select an added pet by that user
3. User can select an available appointment date from a drop down text field
4. After selecting date, user have to press create button to save and reserve that date for appointment
5. Also pet owners are able to see their appointments by the see appointments button
###  Viewing Appointments By Vet:
1. Requires to log in as user type vet
2. Vet's homepage contains a view appointments button
3. By pressing view appointments button, vets are able to see all appointments which pet owners reserve
4. Vets can see their free and busy time via that table
## Architecture:
Pet clinic appointment system is a web project. In developing this web project, we will use the Java as the software language. We will develop our project using the MVC architecture. For this reason, we will use Spring Framework which is compatible with Java.

* Backend: Java, Spring Framework

* Frontend: JSP, Javascript, HTML5, CSS3

* Database: MySQL
 
