# Pet Clinic Appointment System
## Group Name:
Cankaya Software Surfers
## Team Members:
Emre Gedikoğlu, Hasan Batuhan Hasanoğlu, Damla Yıldırım, Berkcan Çelik
## Table of Contents:
* [Vision Statement](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#vision-statement)
* [Feature List](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#feature-list)
* [Domain Analysis](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#domain-analysis)
* [UI Sketches](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#ui-sketches)
* [Key Use Cases](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#key-use-cases)
* [UML Use Case Diagram](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#uml-use-case-diagram)
* [Architecture](https://github.com/emregedikoglu/petclinicappointmentsystem/wiki/Requirements/_edit#architecture)
## Vision Statement:
 Pet clinic appointment system is a web project. Our aim in this project is to help helpless pets with an appointment system. Pet owners are able to register to this system. And after they logged in to the system they can add their pets. Whenever users want to take an appointment for their pets they can create an appointment by choosing a date and pet name. Also, vets are able to access appointments which are waiting. By this system pet owners are not going to wait in veterinary medicine anymore. 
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
![aaa](https://github.com/emregedikoglu/petclinicappointmentsystem/blob/master/Domain%20Analysis.jpg)
## UI Sketches:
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
## UML Use Case Diagram:
![](https://github.com/emregedikoglu/petclinicappointmentsystem/blob/master/Use%20Case%20Diagram%20Profile%20Management.jpg)

![](https://github.com/emregedikoglu/petclinicappointmentsystem/blob/master/Use%20Case%20Diagram%20Appointment%20System.jpg)
## Architecture:
* Backend: Java, Spring Framework

* Frontend: JSP, Javascript, HTML5, CSS3

* Database: MySQL
 
