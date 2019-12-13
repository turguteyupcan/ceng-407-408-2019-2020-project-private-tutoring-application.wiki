## Glossary

| Term | Definition |
| --- | --- |
| User | Person that utilizes and uses the system such as web application, computer, operating system etc. |
| Web Browser | A browser is a generic name for software that allows users to acquire and view information on the web. |
| Admin | Person who owns the most authority on the systems like computer, network, etc. |
| GUI (Graphical User Interface) | A user interface that includes graphical elements such as icons, buttons, etc. to interact with the system. |
| MVC | It is an architectural pattern that is used in software engineering. |
| SDD (Software Design Document) | Description that is written for the software product. |
| UML Diagram | It is a collection of methods that determine and explain how software system is modeled. |

## UML Class Diagram

![UML Class Diagram 3](https://user-images.githubusercontent.com/48491124/70816943-91409f80-1de1-11ea-9e37-6bee631146f8.png)

## Tables

### User Table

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

### Student Table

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

### Tutor Table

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

### Admin Table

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

### Lesson Table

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

### Schedule Table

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

### Comment Table

| Attribute Name | Attribute Type |
| --- | --- |
| commentID **(PK)** | int |
| tutorID **(FK)** | int |
| studentID **(FK)** | int |
| rate | tinyInt |
| comment | string |
| isHide | bool |

## Nodification Table

| Attribute Name | Attribute Type |
| --- | --- |
| nodifID **(PK)** | int |
| tutorID **(FK)** | int |
| studentID **(FK)** | int |
| lessonID **(FK)** | int |
| type | tinyInt |

## UML Database Diagram

![UML Database Diagram 2](https://user-images.githubusercontent.com/48491124/70830600-9f061d00-1e01-11ea-84ea-9a97dacb7624.png)