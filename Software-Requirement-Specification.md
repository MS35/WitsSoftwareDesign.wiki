# 1 Product Scope
Our system is a Class Venue Allocation (CVA) that allows for Venues to be allocated for bookings and managed. A booking includes a course that will be taught the following year at the university, the diagonal, times, course type and class size. These bookings are submitted by lecturers or school administrators to the CVA. The various bookings that are submitted will then be allocated venues by PIMD utilising the CVA when the deadline has been reached.

The CVA will be a web-application and therefore should run on any supported web browser that has an online access. The database will store details about the courses, venues, bookings, as well as the allocation of a booking's details. Not only will the CVA allocate venues for the courses but will also

The benefits of the CVA are the following:
* Automation of a systematic process.
* Optimal allocation of venues

## 1.1 Purpose
The purpose of the project is to deliver quality software that will allow users to be able to log bookings. The software will then generate the allotted venue to accommodate the class on the behest of PIMD. The main goal is to provide quality software that is relevant and provides an accurate solution to accommodate the classes and the development towards a timetable/schedule. 

## 1.2 Product Overview
Our product is a software product that will allow a user to log a booking for a class with the relevant class size. Thereafter at a set date PIMD will be able to let the system generate the allocation of venues to classes that have been booked. The product is used to target the current PIMD Admins, Lecturers, Course Coordinators and School Administrators. The product will maintain an ease-of-use interface to allow for scalability and traversal. 

## 1.3 Product Function
Our product will have the main function of allocating venues to the bookings that have been made in the system. After a booking has been made by staff member it will be submitted to the system. Upon a predetermined date that has been decided, the system and PIMD will run the algorithm that will allow the system to allocate the venues to the bookings that have been made. Members of staff and PIMD are able to make edits to these bookings before the predetermined date, thereafter no changes may be made.

## 1.4 User Classes and Characteristics
Our user class will be Lecturers, Course Coordinators, School Administrators and PIMD. PIMD will be the Super user and be the main focus as they are the major stakeholder.

## 1.5 Operating Environment
The operating environment will be majority of browsers as we will integrate support for most big browsers, the coding environment will be dependent on the section that is being developed. This means that certain sections can or may be developed in an environment of Visual Studio, NetBeans and Eclipse and the languages could possibly be JQuery, Javascript, MySQL, PHP, Bootstrap, and Python. Travis are Coveralls will be integrated into our GitHub to allow for ease of testing and constant integration. 

## 1.6 Assumptions and Dependencies
Our assumptions and dependencies include the fact that we will be receiving the databases of items for venues and courses from PIMD and the University. We assume that we are working with a user that is able to use a system and is trustworthy to do the correct thing. All changes that can be made to a Venue, Course, and User will be done by PIMD or the University and we will receive these changes as they do happen. We are utilising the LDAP and LAMP servers to obtain various other information and are restricted in terms of what we are able to do and obtain from these servers. To simulate this system we will create a scaled down database that will contain a few venues, courses and users. We will be scaling our system in terms of Courses and Venues to only be main campus. 

***

# 2 Intended User and User Goals
Our intended users is PIMD, Lecturers, Staff Administrators and Staff Members. Members are able to interact with the system to allow for bookings to be made and changes to these bookings to be allowed. PIMD is able to manage bookings, set final date of allocation, report and send information of allocations of venues.

## 2.1 User Level Goals
As a member of Staff the ability to make bookings for classes and management of these classes.
PIMD needs to be able to able to manage bookings and set the date for the allocations. To allocate the venues to bookings that have been made. Provide the allocated venues and confer the allocations to the various departments within the university.

## 2.2 Environment
Either at home, work, or anywhere with online access.

***

# 3 Constraints
## 3.1 Legal Issues
Since all databases and information will be maintained internally by PIMD there should be no possible leak of data. Therefore we foresee no need of legality issues as all data is following the correct security protocols within departments therewith. 

## 3.2 Implementation and Software
The software architecture that we decided to use for our system is the Layered architecture. A [Layered architecture](https://en.wikipedia.org/wiki/Multitier_architecture) also known as multitier architecture (often referred to as n-tier architecture) or multilayered architecture is a client–server architecture in which presentation, application processing, and data management functions are physically separated. The most widespread use of multitier architecture is the three-tier architecture. In terms of application we decided to implement our system using the languages JQuery, Javascript, MySQL, PHP, Bootstrap and we will be using Python for the optimization of venue allocation. The diagram below is the Architectural diagram of the Layered Architecture that we are using 
![WitsArchitecture (7).png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/WitsArchitecture%20(7).png)

***

## 3.3 Hardware
Since our system is an online web-application, it is constrained by the response time and
performance of the server and internet connection.

***

# 4 Pricing and Implementation Costs
The possible costs that we may incur are:

-A domain for the web-application.
R197 once-off (.co.za)
https://www.afrihost.com/site/product/domain registration

-A server to host the web-application.
R4850($358) upfront
(Standard 1 year term: t2.micro for Windows with SQL Web in EU-frankfurt)
https://aws.amazon.com/ec2/pricing/reserved-instances/pricing/

-Development time and maintenance.
Subject to working hours and consulting rates of the development team.

***

# 5 Quality
## 5.1 Correctness


## 5.2 Reliability and Efficiency
Because the CVA is a web-application, the reliability of the system is reliant on the performance 
and response time of the server and internet connection.

## 5.3 Integrity
We should make use of SSL, TSL, and HTTPS to ensure security within our system's online
connections and data communications.

## 5.4 Usability and Portability
Since we do not plan on including a help function (for novice users) within our web-
application, we want to implement the user interface to be as simple and user friendly
as we can make it, to promote ease-of-use over ease-of-learning.
We will make use of HCI principles and keep consistency throughout the web-application's
interfaces. This will allow users to become comfortable and familiar with using the system.
Since the CVA is a online web-application, it can be used on all supporting web browsers
(PC and mobile devices) and this allows the user to run the CVA wherever they may be,
granted they have good internet connection.

## 5.5 Maintainability, Flexibility and Reusability
Throughout implementation, we will develop the back-end and front-end software in a logical
and consistent way so that we may easily make software changes if needed and if a problem
occurs, we may locate and x the issue easily. This also allows us to adequately reuse some
parts of the software.

## 5.6 Testability
To ensure that our system is implemented correctly, we will make use of interface, validation
and database testing.

Interface testing will be used to check that all UI components (such as buttons) work and
trigger their respective processes such as passing data from the forms to the database, changing pages, etc.

Validation testing will be used to check and ensure that all data entered and passed from
the interface forms to the database is of correct data type and format.

Database testing will be used to check and ensure that data is captured and stored correctly within their respective data stores and attributes. This also ensures that our Venue Allocation algorithm retrieves and makes use of correct data to provide an accurate allocation to a venue.

***

# 6 External Interface Requirements
## 6.1 User Interfaces
The design of our user interface plans to include both elegance and functionality, the GUI
design is planned to suit all users and allow for users of all ages to easily engage with
the application. We plan to ensure that our application has ease of navigation and a user
interface that is both stylish and current.

## 6.2 Hardware Interfaces

## 6.3 Software Interfaces

***
