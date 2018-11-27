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

We are limited by our implementation time as we are students with our own time constraints.
The user is constrained to using a supported browser in order to make use of our web-
application.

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
The Lecturer, Administrator will login into the system. Based on the classes that they are able to view, they are then able to make a booking request on the system and submit it. The system allows the submission of new bookings and edits of these bookings until predetermined deadline. This deadline is provided by PIMD. Upon reaching the deadline the system will then run the CVA algorithm to allocate the respective bookings to venues. PIMD is then able to provide this information to the respective departments. PIMD is also able to deal with Outliers that either do not meet requirements (eg: Class size to large) or classes that haven't been allocated, by running the algorithm again or contacting respective departments for edits of their bookings.

## 5.2 Reliability and Efficiency
Because the CVA is a web-application, the reliability of the system is reliant on the performance 
and response time of the server and internet connection.

## 5.3 Integrity
Since the CVA generates the required venue allocation by making use of the data from various
faculties databases, we need to ensure that these databases are secure to protect each faculties confidentiality.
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
occurs, we may locate and fix the issue easily. This also allows us to adequately reuse some
parts of the software.

## 5.6 Testability
To ensure that our system is implemented correctly we have utilised test driven development and continuous integration throughout the SDLC. As well we have made sure to also make use of interface, validation and database testing.

Test Driven Development and Continuous Integration has been utilised complimentary to one another by the fact that we only provided resources or developed a component if we knew how it was to be tested. All of our documentation and code, with tests, have consistently been pushed and stored on our GIT repository. This means that every new component that was being made and added to GIT would be tested as whole and see of the system worked as a whole with each unit working with one another.

Interface testing will be used to check that all UI components (such as buttons) work and
trigger their respective processes such as passing data from the forms to the database, changing pages, etc.

Validation testing will be used to check and ensure that all data entered and passed from
the interface forms to the database is of correct data type and format.

Database testing will be used to check and ensure that data is captured and stored correctly within their respective data stores and attributes. This also ensures that our Venue Allocation algorithm retrieves and makes use of correct data to provide an accurate allocation to a venue.

Algorithm testing will be used to check and ensure that our Class Venue Allocation algorithm works
and produces a correct allocation for venues that is also mapped-out for the user.

***

# 6 External Interface Requirements
## 6.1 User Interfaces
The design of our user interface plans to include both elegance and functionality, the GUI
design is planned to suit all users and allow for users of all ages to easily engage with
the application. We plan to ensure that our application has ease of navigation and a user
interface that is both stylish and current.

## 6.2 Hardware Interfaces
Due to the sheet scale of the project the need for dedicated devices and support hardware
is not necessary at this point in time, but as the project evolves and user feedback is received it could call for the use of large scale severs with multiple threads to store all user information and allow for multiple user access at a single point in time.

## 6.3 Software Interfaces
The software architecture that we decided to use for our system is the Layered architecture. In terms of application we decided to implement our system using the languages JQuery, Javascript, Bootstrap and we will be using Python for the optimization of venue allocation.

Our database will be developed on a MySQL server as it works well with the framework and architecture
as well as PHP, has a huge amount of functionality and allows for scalability and growth of the software if needed.

***

# 7 Security Requirements

This product has several security and privacy issues that must be addressed. Concerning
user authentication the system will require valid user login details,such as they will require a unique user-name and password pair to ensure no cross contamination of private user information and to prevent access to the users sensitive and personal stored information, such as home or work address, email address, personal details and password. The developers will also have to provide guarantees to the faculties and PIMD that provide classified and valuable databases of their classes and venue information that no malicious user or third party will be able to obtain this data beyond the intended scope of the system.

***

# 8 Design and Domain Models (UML)

For our system, Class Venue Allocation (CVA), we constructed the following models as we found these appropriate for the implementation of our web-application.

- Entity-Relationship Diagram
- Use Case Diagram
- Data Flow/Activity Diagram
- Component Diagram
- Deployment Diagram
- Sequence Diagram

Only for the sake of producing a prototype of our system at this stage, we have decided to
store the database internally for now since the LAMP server is unavailable due to external conflicts. 
Our web-application thus stores the data internally in Visual Studio.

## 8.1 Entity-Relationship Diagram

The Entity-Relationship Diagram (ERD) were constructed according to
the following business rules:

![Entity-Relationship Diagram .png](https://github.com/MS35/WitsSoftwareDesign/blob/master/db/venue_allocations_db.png)

## 8.2 Use Case Diagram

The use case diagram provides an overview of the set of use cases and the actors that interact
with them.
Our system has six actors: The Lecturer, The Course Admin, PIMD, Developer and two external actors, LDAP and LAMP server.
The Developer is responsible for the maintenance of the system's functional processes as well
as which Courses are added or removed from the system.
The Lecturer and Course Admin will view available courses and make a booking for them respectively.
The LDAP and LAMP server is will be external tools used to store data and where the system will be housed.

![Use Case Diagram-Lecturer .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Use%20Case%20Diagrams/Create%20venue%20booking.png)

Use Case Diagram for Lecturer/Course Admin

![Use Case Diagram-PIMD .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Use%20Case%20Diagrams/PIMD%20Admin%20Access.png)

Use Case Diagram for PIMD

![Use Case Diagram.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/CVA%20Use%20Case%20Diagram.png)

Use Case Diagram for System

## 8.3 Data Flow/Activity Diagram

In the system the before a user is able to do their respective duties they first need to be autheticated, thereafter depending on their respective roles will be given the rights.
A lecturer and Course Admin will be able to make bookings for courses and edit these bookings before the deadline date. Thereafter they will be able to see the venue allocations that the system has generated after the deadline has been reached.
PIMD will be able to view bookings, edit these bookings, run the venue allocation algorithm as well view these allocations thereafter.

![Login.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/Login.png)

Activity Diagram to see how a user logs into the system and if authenticated redirected to their respective homepage.

![Make Booking.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/Make%20Venue%20Booking.png)

Activity Diagram depicting the way a Lecturer/Course Admin will make a booking on the system.

![View Booking.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/Lecturer-Admin%20Bookings%20Viewing.png)

Activity Diagram depicting the way a Lecturer/Course Admin will view a booking on the system.

![View Booking1.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/PIMD%20View%20Bookings.png)

Activity Diagram depicting the way a PIMD will view a booking on the system.

![View Allocation.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/Lecturer-Admin%20Venue%20Allocations%20Viewing.png)

Activity Diagram depicting the way a Lecturer/Course Admin will view a venue allocation on the system.

![View Allocation1.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Activity%20Diagrams/PIMD%20Venue%20Allocations%20Viewing.png)

Activity Diagram depicting the way a PIMD will view a venue allocation on the system.

## 8.4 Component Diagram

![Component Diagram.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/CVA%20Component%20Diagram.png)

## 8.5 Deployment Diagram

![Deployment.png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Deployement%20Diagram.png)

## 8.6 Sequence Diagram

![Lecturer-login .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Sequential%20Diagrams/Lecture%20and%20Course%20Admin%20login%20.png)

...

![PIMD-Login .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Sequential%20Diagrams/PIMD%20Admin%20login%20.png)

...

![PIMD-View-Booking .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Sequential%20Diagrams/PIMD%20view%20bookings.png)

...

![Venue application .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Sequential%20Diagrams/Venue%20application.png)

...

![View personalised booking .png](https://github.com/MS35/WitsSoftwareDesign/blob/doc/WitsSoftwareDesign-doc/Sequential%20Diagrams/View%20personalised%20booking.png)

## 