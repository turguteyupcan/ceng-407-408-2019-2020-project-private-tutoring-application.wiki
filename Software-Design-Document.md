# Project Information

### Project Title
Private Tutoring Application

### Team Members
* Hande Aydın (c1511410@studentcankaya.edu.tr)
* Eyüp Can Turğut (c1411062@student.cankaya.edu.tr)
* Damla Yıldırım (c1411068@student.cankaya.edu.tr)
* Serhat Cenkayoğlu (c1511301@student.cankaya.edu.tr)

### Advisors

* **Advisor:** Roya Choupani
* **Co-Advisor:** Faris Serdar Taşel

### Course and Semester
Ceng 407 & Fall Semester 2019-2020 

# Table of Contents

#### [1. INTRODUCTION](#intro)  

* [1.1. Purpose](#purpose)
* [1.2. Scope of Project](#scope)
* [1.3. Glossary](#glossary)
* [1.4. Overview of Document](#overview)
* [1.5. Motivation](#motivation)

#### [2. PLATFORMS TO BE USED](#deployment)

* [2.1. MSSQL](#mssql)
* [2.2. ASP.NET](#asp)
* [2.3. C#](#c)
* [2.4. HTML CSS JS](#html)

#### [3. SYSTEM ARCHITECTURE](#sysarc)

* [3.1. Architectural Design](#arcdes)
* [3.1.1. User](#user)
* [3.1.2. Teacher](#teacher)
* [3.1.3. Student](#student)
* [3.2. UML Class Diagram](#uml)

#### [4. DATABASE DESIGN](#databasedes)

* [4.1. Database Tables](#tables)
* * [4.1.1. User Table](#usetab)
* * [4.1.2. Student Table](#stutab)
* * [4.1.3. Tutor Table](#tutab)
* * [4.1.4. Admin Table](#adtab)
* * [4.1.5. Lesson Table](#lestab)
* * [4.1.6. Schedule Table](#schtab)
* * [4.1.7. Comment Table](#comtab)
* * [4.1.8. Nodification Table](#nodtab)
* [4.2. Database Diagram](#databasedia)

#### [5. INTERFACE DESIGN](#interface)
#### [6. REFERENCES](#ref)
#   
<a name="intro"/>

# 1. INTRODUCTION

<a name="purpose"/>

## 1.1. Purpose
The aim of our project is to create a platform to meet teachers who provide private lessons and students who want to take private lessons. Our target audience is students who want to take private lessons and teachers who want to give private lessons. the target audience will be able to use this platform to provide private lesson interaction. In this platform we will be able to see which students want to take which courses and which teachers are teaching which courses. Students will also be able to see in which districts the teachers who are giving the courses they want can give lectures so that they can easily reach and meet. The main purpose of this project is to meet people who want to take and give private lessons safely and quickly. This software document includes class diagram, activity diagram, system architecture and motivation.

<a name="scope"/>

## 1.2. Scope of Project
It is a web project that includes people who want to take private lessons and who want to take private lessons. We realize that time is one of the most important things for users. Users hope to reach the page quickly, users who can not get what they want in terms of speed will not want to visit the site again. At the same time, if more than one user wanted to connect to the site at the same time, our site would lose serious speed. But with ADO.Net we overcome these problems. With ADO.Net, we are able to quickly make connections with the database and withdraw data. This project table, user, courses, calendar and so on. will use a database that contains all the necessary information. Details of database tables are described in this document.
We use MVC, an architectural software, to determine how to allocate responsibilities on the code for our web project. In the classical understanding, all the information drawn from the database, the piece of code that holds this information and the pieces of code that make up the texts on the screen are together. In addition, when we want to change an information on the screen, the tasks performed by the save button are always in a combination of the codes that take the text from the screen and convert it to a code and save it in the database. We solve this with MVC.
There are admin and user in our project. Users are divided into two groups as taking courses and giving courses. If the user is not yet registered in the system, he cannot fully access the site. After the user becomes a member of the system, the user enters the system with the member name and password of his choice. The administrator makes the necessary approvals from the back and presents the updated data to the users. The registered user can select data from the system according to the updated data and create data. When the user exits the system can exit.

<a name="glossary"/>

## 1.3. Glossary

| Term | Definition |
| --- | --- |
| User | Person that utilizes and uses the system such as web application, computer, operating system etc. |
| Web Browser | A browser is a generic name for software that allows users to acquire and view information on the web. |
| Admin | Person who owns the most authority on the systems like computer, network, etc. |
| GUI (Graphical User Interface) | A user interface that includes graphical elements such as icons, buttons, etc. to interact with the system. |
| MVC | It is an architectural pattern that is used in software engineering. |
| SDD (Software Design Document) | Description that is written for the software product. |
| UML Diagram | It is a collection of methods that determine and explain how software system is modeled. |

<a name="overview"/>

## 1.4. Overview of Document
This chapter provides information about the general items of the documentation.
In section 1, we explained the general purpose of the project and its target audience. we gave information about the general tools used in the project.
In the second section, we explained the scope of the project with whom and how it interacted and the interaction of the tools with the user during this interaction process.
In the 3rd section, the terms we use in the documentation have a dictionary meaning.
In section 4, we talked about the general factors that led us to make this project. We also explained our main sources of motivation.
In the 5th section, we talked about the general architectural structure of the project. These are divided into three parts as database, interface and cod part separately.
7th, 8th and 9th sections we talked about class, activity and use case diagrams.
In the 10th section, we explained the interface design by supporting it with visuals.

<a name="motivation"/>

## 1.5. Motivation
We ara a group of senior students in computer engineering department. Our main motivation in choosing this project is our search for solutions to some problems in our student life.
We needed such a platform when we wanted to take private lessons from the courses we failed. We encountered brochures distributed by teachers who wanted to give private lessons in our school. We witnessed that teachers who want to give private lessons have problems finding students. We took such a step to solve this problem. When we talked to our group friends, we decided that this was a big problem and we had to develop a project that solves this problem. We learned how to develop this system in web development.

<a name="deployment"/>

# 2. PLATFORMS TO BE USED

<a name="mssql"/>

## 2.1. MSSQL
MSSQL is a suite of database software published by Microsoft and used extensively within our enterprise.

<a name="asp"/>

## 2.2. ASP.NET
ASP.NET is an open-source server-side web application framework designed for web development to produce dynamic web pages developed by Microsoft to allow programmers to build dynamic web sites, applications and services. [2]

<a name="c"/>

## 2.3. C#
C# is a general object-oriented programming (OOP) language for networking and Web development. C# is specified as a common language infrastructure (CLI) language.[3]

<a name="html"/>

## 2.4. HTML CSS JS

HTML is the standard markup language for Web pages.[4] Cascading Style Sheets, or CSS, allow you to specify things like the font you want on your page, the size of your text, whether the page is to have 2 columns, whether your text is to be in bold or italics, and so on. In other words, it is the part that lets you control the appearance of your web page.[5] Javascript (JS) is a scripting languages, primarily used on the Web. It is used to enhance HTML pages and is commonly found embedded in HTML code. [6]

<a name="sysarc"/>

# 3. SYSTEM ARCHITECTURE

<a name="arcdes"/>

## 3.1. Architectural Design

<a name="user"/>

### 3.1.1. All User
All users
Name: All users: Student and teacher
Type: Web page
Note: The user must log in to access the personal login page. The user can login to the system with their chosen username and password. After login, you will be redirected to the homepage. On the Homepage the user can view his own calendar. At the top of the main page, there is a search button, course schedule editing button, profile and notification buttons. It can also provide information from the top-rated and interested parts on the left side. When the user enters the search section, the page is divided into two sections. Filter options are available for searching on the left side. On the right side there are photographs, names, surnames and brief summaries of various teachers. Clicking on the short teacher information will lead you to a new page that gives detailed information of the teacher. This page includes the teacher's curriculum, the teacher's CV, the teacher's rating, the photo, and the comments about the teacher. In addition, the user who wants to take courses in the same page can see which courses the teacher gives. By selecting the empty parts above the syllabus, he / she can send a request to the teacher that s / he wants to take the syllabus. The teacher can see these requests on the notifications page by clicking the notifications button on the main page. From the notifications page, you can see the information of the people who send requests and communicate with the same people. It can also approve or reject incoming requests.

Operations:
Introduction (), View Timetable (), View Personal Information (), Set Schedule ()
These four operations are common to user types.
Name: Introduction ()
Prerequisite: All information about users comes from the database.
Post condition: The user can view the course schedule and personal information. Can set personal information and syllabus.
Exception Path: If the information, user name and password or click on the log out button.
Flow of events:
1) User opens Private Tutoring Application website.
2) User clicks the input button.
3) The system logs on.

Name: View Personal Information ()
Prerequisite: Introduction to the system.
Final condition: The user can see personal information.
Exception Path: None
Events Flow:
When the user logs in to the system, they can see personal information on my profile page.
Name: View Course Calendar ()
Prerequisite: Login to the system.
After the condition: The user can see the syllabus.
Exception way: None

Events Flow:
When the user enters the system, he can see the syllabus on the main page.

Name: Set Schedule ()
Prerequisite: Access the Edit page
Post-Condition: The user can update the syllabus.
Exception Path: None

Events Flow:
1) The user clicks the edit schedule button on the main page.
2) Makes necessary updates on the opened page.
3) Save by clicking the Save button.

<a name="teacher"/>

### 3.1.2. Teacher
Name: Request to Open a Course ()

Pre-condition: Login to the system and enter all the necessary information about the course.
Post-requisite: The teacher makes a request for a course.
Exception Path: If the teacher has already been required for this lesson, or clicks to the cancel button.
Flow of events:
1) Teacher clicks the profile button on the home page.
2) After accessing the profile page, click the create course button.
3) Complete the necessary information for the course and click the save button.
4) The system goes to the request to open the course.

<a name="student"/>

### 3.1.3. Student
Name: Request to Take Courses ()
Pre-condition: Login to the system and make the necessary choices related to the course.
Post-condition: The student requests for a course.
Exception Path: If the student has already been required for this lesson, or clicks to the cancel button.

Events Flow:
1) The student searches for the desired course or teacher in the search button on the homepage.
2) In the page that opens, it filters the courses or clicks on the teacher profile.
3) According to the profile page of the teacher, according to the courses given in the course schedule of the teacher, he / she sends a request according to his wish.
4) According to the request, the course can take or not.

<a name="uml"/>

## 3.2. UML Class Diagram

![UML Class Diagram 3](https://user-images.githubusercontent.com/48491124/70816943-91409f80-1de1-11ea-9e37-6bee631146f8.png)

<a name="databasedes"/>

# 4. DATABASE DESIGN

<a name="tables"/>

## 4.1. Tables

<a name="usetab"/>

#### 4.1.1. User Table

| Attribute Name | Attribute Type |
| --- | --- |
| userId **(PK)** | int |
| userType | int |
| userName | nvarchar(30) |
| userSurname | nvarchar(30) |
| userAge | tinyInt |
| userNick | nvarchar(30) |
| userPassword | string |
| userPhone | int |
| educationStatus | string |
| email | string |
| loginStatus | bool |
| ipAdress | string |

<a name="stutab"/>

#### 4.1.2. Student Table

| Attribute Name | Attribute Type |
| --- | --- |
| studentId **(PK)** | int |
| studentName | nvarchar(30) |
| studentSurname | nvarchar(30) |
| studentAge | tinyInt |
| studentNick | nvarchar(30) |
| studentPassword | string |
| studentPhone | int |
| educationStatus | string |
| email | string |
| registerDate | date |
| studentScheduleId **(FK)** | int |

<a name="tutab"/>

#### 4.1.3. Tutor Table

| Attribute Name | Attribute Type |
| --- | --- |
| tutorId **(PK)** | int |
| tutorName | nvarchar(30) |
| tutorSurname | nvarchar(30) |
| tutorAge | tinyInt |
| tutorNick | nvarchar(30) |
| tutorPassword | string |
| tutorPhone | int |
| graduaitonStatus | string |
| email | string |
| CV | string |
| registerDate | Date |
| tutorScheduleId **(FK)** | int |

<a name="adtab"/>

#### 4.1.4. Admin Table

| Attribute Name | Attribute Type |
| --- | --- |
| adminId **(PK)** | int |
| adminName | nvarchar(30) |
| adminSurname | nvarchar(30) |
| adminAge | tinyInt |
| adminNick | nvarchar(30) |
| adminPassword | string |
| userPhone | int |
| email | string |

<a name="lestab"/>

#### 4.1.5. Lesson Table

| Attribute Name | Attribute Type |
| --- | --- |
| lessonId **(PK)** | int |
| tutorId **(FK)** | int |
| lessonName | string |
| lessonCategory | string |
| lessonLevel | string |
| lessonDefinition | string |
| priceMin | double |
| priceMax | double |
| adress | string |

<a name="schtab"/>

#### 4.1.6. Schedule Table

| Attribute Name | Attribute Type |
| --- | --- |
| scheduleID **(PK)** | int |
| tutorID **(FK)** | int |
| studentID **(FK)** | int |
| lessonID **(FK)** | int |
| hour | int |
| day | tinyInt |
| week | tinyInt |
| year | int |
| note | nvarchar(255) |
| status | tinyInt |

<a name="comtab"/>

#### 4.1.7. Comment Table

| Attribute Name | Attribute Type |
| --- | --- |
| commentID **(PK)** | int |
| tutorID **(FK)** | int |
| studentID **(FK)** | int |
| rate | tinyInt |
| comment | string |
| isHide | bool |

<a name="nodtab"/>

#### 4.1.8. Nodification Table

| Attribute Name | Attribute Type |
| --- | --- |
| nodifID **(PK)** | int |
| tutorID **(FK)** | int |
| studentID **(FK)** | int |
| lessonID **(FK)** | int |
| type | tinyInt |

<a name="databasedia"/>

## 4.2. Database Diagram

![UML Database Diagram 2](https://user-images.githubusercontent.com/48491124/70830600-9f061d00-1e01-11ea-84ea-9a97dacb7624.png)

<a name="interface"/>

# 5. INTERFACE DESIGN

![create course](https://user-images.githubusercontent.com/56114847/70831919-de823880-1e04-11ea-91ab-4e5b23ec02c0.PNG)

![main page](https://user-images.githubusercontent.com/56114847/70831921-de823880-1e04-11ea-82aa-0ffe17983800.PNG)

![profile](https://user-images.githubusercontent.com/56114847/70831923-df1acf00-1e04-11ea-9d4f-15e3c1a37276.PNG)

<a name="ref"/>

# REFERENCES

[1] MSSQL (Atlantic),

https://www.atlantic.net/what-is-mssql/

[2] Wikipedia,

https://en.wikipedia.org

[3] C# (Technopedia),

https://www.techopedia.com/definition/26272/c-sharp

[4] HTML (W3Schools),

https://www.w3schools.com/html/default.asp

[5] HTML Tutorial (The Site Wizard),

https://www.thesitewizard.com/html-tutorial/what-is-html.shtml

[6] Javascript (Technopedia),

https://www.techopedia.com/definition/3929/javascript-js