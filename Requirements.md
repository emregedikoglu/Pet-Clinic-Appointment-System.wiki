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
![](https://lh3.googleusercontent.com/huGaq3vMz59k_ITQIAyse8ABLdJamVa8tR3wGxLlrNYxVKLs06Q2mvv-f6CpRI4onLMjH5OYjkaKsbI6WA-_3OlN300xgVLv-bJlZCGl)
### Register Page:
![](https://lh5.googleusercontent.com/cSQpwVDbGQWZqaNT39lVgdF-fzv8_HaKuyptt5-ZpPoOYufJCUz9yu448Z3ZLET8JeN4b6t1Ccta63zmHQ16k1ZvY5uFEKYhFjcP-ezt)
### Home Page:
Home page is the page where the pet owner users are redirected to the system after login.

![](https://lh3.googleusercontent.com/nuY-3zY7QmcUDzSh99jA2JCvxzaM3YthPEHRiK0jAIidjhZNmz6jJAMNoHyX3qABgBr6fhfjghb6vRrr3ohe_hHZpdOQr_NEhZtDbjp8)
### My Pets Page:
My pets page is the page where the pet owner users can view the pets they have saved in the system.

![](https://lh4.googleusercontent.com/tI90ddmeOS6DLfI7QJCb599PQyTlpK1UYHRK6TR-cTb5Kn2DgWVnlx9B250ssfn1tZdPTABQqKDqQEeouZHJRDdYyY9IhJS6U2-VVLwl)
### My Appointments Page:
My appointments page is the page where the pet owner users can view the appointments they have saved in the system.

![](https://lh3.googleusercontent.com/mzZUFUPMsYqYjb9LIv2WF0aqggO8L2zhFisXvQXZZYoP-1dXvIsGqkmS4U94wwjVhR1HXclwrM32vumiUL4ErmiwelWBjhBcflPTrsTt)
### Get Appointment Page:
Get appointment page is the page where the pet owner users can request an appointment from the system.

![](https://lh5.googleusercontent.com/4I5HMWU02mxIUcX4ftPY6pldey7To4Kg97cVfXLIFlqEsG4d9yV9oIn9bqj6HjTHiJs_sRKOlZ4A_o3BsabcCafEiI26nv1KYccuSwMq)
### All Appointments Page:
The all appointments page is the page where vet users view all appointments in the system.

![](https://lh6.googleusercontent.com/5ZEEzI0NbsWmTwLj_kh_nEaYUTRAW6Bi4DXgY7sBEATr9kzPUHW8XMvVw6_h1_bvJbb6RKmiZxITZ1dOuA7YWQ_qZWbZaOFEQy_ojseU)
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
 
