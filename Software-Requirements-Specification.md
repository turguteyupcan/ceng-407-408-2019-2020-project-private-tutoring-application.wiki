## Table of Contents  
#### [1. INTRODUCTION](#intro)  
* [1.1 Purpose](#purpose) 
* [1.2 Vision Statement](#visionstatement)  
* [1.3 Glossary](#glossary)
 
#### [2. OVERALL DESCRIPTION](#overalldesc)  
* [2.1 Product Perspective](#productperspective) 
* [2.2 Development Methodology](#developmentmethodology)  

#### [3. REQUIREMENTS SPECIFICATION](#reqspe) 
* [3.1 External Interface Requirements](#exintreq) 
* [3.1.1 User Interfaces](#userinterfaces) 
* [3.1.2 Hardware Interfaces](#hardwareinterfaces) 
* [3.1.3 Software Interfaces](#softwareinterfaces)
* [3.1.4 Communication Interfaces](#communicationinterfaces) 
* [3.2 Functional Requirements](#funcreq)
* [3.2.1 Product Functions](#productfunctions)
* [3.2.2 Use Case Diagram](#usecasedia)

#### [4. ARCHITECTURE](#arc) 

<a name="intro"/>

# 1. INTRODUCTION

<a name="purpose"/>

## 1.1 Purpose

This document is a software requirement specification for our private tutoring application project which is based on web. Main purpose of this document is to give detailed information about the functionalities, constraints and software requirements of the project. The purpose of this document is describing our private tutoring application. The main purpose of the project is to develop a high-quality application with education theme, which available on all platforms that supports web. There are two types of users, student and teacher. The first type of user (student) can register and take classes that have been on database. The second type of user (teacher) can create classes. Also, every user can register as both kind of user types.

<a name="visionstatement"/>

## 1.2 Vision Statement

Our aim in this project is to create a platform that will bring students and tutors together. Students who want to take private lessons and teachers who want to give private lessons can register to the system.

Students can choose courses from the appropriate parts of the instructor's course schedules and send course requests.

Students will be able to pre-select price and location information from the search criteria section. As the system matches students 'and teachers' basic criteria, these issues will easily be overcome.
Feature List:
The main feature of the project is that it brings together teachers who want to give private lessons and students who want to take private lessons. Algorithms:
1. Adding courses.
2. Search for private courses according to criteria.
3. Creating a course schedule.

* Registered teachers can create new courses.
* Students can choose the appropriate courses according to their schedule.
* Teachers may postpone their private lessons.
* Upcoming tutoring and canceled tutoring will be notified to the user screen.
* Teachers and students can see each other's profile information and communicate.

<a name="glossary"/>

## 1.3 Glossary

| Term | Definition |
| --- | --- |
| User | Person that registers and uses the web application. |
| Registeration | The process to start a membership in web application. |
| Login | Entering the system via user name and password. |
| Schedule | Table of courses that user have taken. |
| Chat | A system of communication with the internet path seeker. |
| Contact | Communicating with student or teacher in order to give or receive specific information about course. |
| Profile Page | User's own personel page that has specific information about who s/he is. |
| Notification | The action of notifying when there is a progress about accepted or refused request, feedback, message etc.|
| Comment | Commentary of students that took courses about related teacher. |
| CV | It is a document in which it describes person's work experiences, responsibilities, achievements, competencies and skills. |

<a name="overalldesc"/>

# 2. OVERALL DESCRIPTION 

<a name="productperspective"/>

### 2.1 Product Perspective

Private Tutoring Application is a platform that aims to unite people who want to take and give private lessons. Users who want to take courses can access the instructors by selecting the features they want, and users who want to teach can easily communicate to provide services.

<a name="developmentmethodology"/>

### 2.2 Development Methodology
![](https://images.app.goo.gl/jx4UoxGCiZT5LfuC6)   
We will benefit from the agile software development process in our project. To give some information about the agile software process;
Agile methodology is a special approach to project management used in software development. This method helps teams respond to the foresight of the software development process. With incremental, iterative business sequences known as Sprint.

Sprint is the time allocated for a phase at the end of a project. When the sprints expire, the project is deemed completed. There may be disagreement among Team Members about whether developing is satisfactory; however, it will not be done in a project before the project is completed. The remaining phases of the project continue to be developed inside in their own time.

Benefits of using the agile method:
The agile method derives from the experience of leading software experts in real life projects. This has removed the challenges of traditional development and links at the borders. Then the agile method was considered a better solution than the project developer in the industry. Immediately its immediate software developer used a form of agile method. This method provides a light framework for auxiliary teams. Helps them work and focus on fast delivery. This focus provides assistance to skilled organizations in reducing overall risks associated with software development.

![](https://github.com/turguteyupcan/ceng-407-408-2019-2020-project-private-tutoring-application/blob/master/hande.jpg)

<a name="reqspe"/>

# 3. REQUIREMENTS SPECIFICATION 

<a name="exintreq"/>

## 3.1 External Interface Requirements

<a name="userinterfaces"/>

### 3.1.1 User Interfaces

This app has been developed for anyone who wants to use it. Users can access the site via the web. The home page consists of login and register section and site information. After login, profile pages are accessed. The profile page has been created specifically for users taking courses or giving lectures. This page consists of searching, updating profile, notification and calendar.

<a name="hardwareinterfaces"/>

### 3.1.2 Hardware Interfaces

There are no external hardware interface requirements.

<a name="softwareinterfaces"/>

### 3.1.3 Software Interfaces

Our application is a web-based software, so the application requires an internet browser.

<a name="communicationinterfaces"/>

### 3.1.4 Communication Interfaces

There are no external communication interface requirements.

<a name="funcreq"/>

## 3.2 Functional Requirements

<a name="productfunctions"/>

### 3.2.1 Product Functions

![Login](https://user-images.githubusercontent.com/48491124/69289478-b93b4980-0c0d-11ea-923a-ec5b5b3a5f95.jpeg)

**Log In:** User fills necessary information which are user name and password and enters the system.

![Register](https://user-images.githubusercontent.com/48491124/69289630-323aa100-0c0e-11ea-9d8a-731b29925ef9.jpeg)

**Register:** User becomes a member to log into the system.

![Search](https://user-images.githubusercontent.com/48491124/69291808-5a79ce00-0c15-11ea-85e9-1274d01357a4.jpeg)

**Search:** User searches the course or teacher name to find avaible courses easily.

![Edit](https://user-images.githubusercontent.com/48491124/69291807-5a79ce00-0c15-11ea-95f8-90b343087f74.jpeg)

**Edit:** User can manage the schedule. If there is a necessary situation, classes can be edited as cancelled, postponed, changed, etc.

![Send Request](https://user-images.githubusercontent.com/48491124/69291810-5a79ce00-0c15-11ea-8b56-ce6799c01385.jpeg)

**Send Request:** To take avaible course, student sends a request to the teacher. If teacher accepts, student takes the course. Else, student can't take that course.

![Add Course](https://user-images.githubusercontent.com/48491124/69291811-5a79ce00-0c15-11ea-98d9-0d21efbfd97d.jpeg)

**Add Course:** If student can't find the course that s/he want to learn, a new course could be added.

![Confirm](https://user-images.githubusercontent.com/48491124/69291812-5b126480-0c15-11ea-9a26-f36c38cb423c.jpeg)

**Confirm:** If there is a request about class, teacher confirms it to give a lecture.

![Contact](https://user-images.githubusercontent.com/48491124/69291813-5b126480-0c15-11ea-88bb-ca2959b9badd.jpeg)

**Contact:** To meet and deal, teacher and student contact via chatting.

<a name="usecasedia"/>

## 3.2.2 Use Case Diagram

![Basic Use Case Diagram](https://user-images.githubusercontent.com/48491124/69375981-84d19700-0cba-11ea-9dfb-faf1a3906206.jpeg)

<a name="arc"/>

## 3.2.3 Activity Diagram

<img width="1077" alt="Ekran Resmi 2019-12-13 17 47 19" src="https://user-images.githubusercontent.com/48296116/70831417-957db480-1e03-11ea-8257-940711c1ac09.png">

# 4. ARCHITECTURE

**Database:** SQL Server

**Back-End:** C#, .NET Framework

**Front-End:**  Javascript, CSS 3, HTML

## 5. REFERENCE
https://images.app.goo.gl/K2FewpPosejPrDqv9