Welcome to the Gator-News wiki!

**Project Idea:**

This is a course project for Software Engineering (CEN5035). This project aims to build a Full Stack Web Application known as Gator News. This is a platform where students at University of Florida can interact with each other as well as know about ongoing events, activities which are taking place as part of the Campus. Students are free to follow each other and share stories and posts related to the University.

**Tech Stack Used:**

* Front End - React 
* Back End - GoLang 
* Databases - MongoDB

**Frontend Demo:**
https://youtu.be/Gzo_MphEFjE

**Backend Demo:**
https://youtu.be/QCVHm1Tpxgc

**Project Accomplishments:**

Backend:
1. Created a database on MongoDB and established the connection in the backend

1. Hosted the backend APIs on https://gatornews.herokuapp.com/

1. Created user model that contains the user information

1. Built Registration API which takes email and password to get the user started to use the application. The data is then stored in users collection in gatorNews DB

1. Login API was created which would take email, and password. The credentials are validated with the login credentials stored in Database. A JWT (JSON Web Token) is generated which is valid through the session

1. User profile can be retreived by calling View Profile API which takes JWT and User ID. User profile is output as a JSON object with all the non-empty fields populated

1. A user's profile can be modified with a call to Modify Profile API with JWT and user updated profile as a JSON object in the HTTP body

1. The logged in user can post a message (news or gossip). Post API can be used to post a message with a Authorized JWT and HTTP body with "message" property.

**Frontend:** - Youtube Link for Sprint 1 summary: https://youtu.be/Gzo_MphEFjE

1. Created User Login and Registration System

1. Added Validation For Login and Registration using API Endpoints Created from Backend to check User successful registration and Login.

1. Added Logout Functionality using Token System against the Server

1. Added Routing Mechanism for responsive UI and to shift between frames efficiently

1. Designed and Created Pages and Routes for User Profile

1. Developed Hooks to retrieve User Information from Auth and User IDs

1. Incorporated Buzz Functionality as part of the application for Registered Gators to Post information on the Feed.

1. Designed a Modal for obtaining the Tweets of the User and displaying them as part of their Profile Feed.

**Team Members**

* Tejaswini Kumkum 
* Alekhya Gollamudi 
* Jayanth Atcha 
* Sai Kumar Malve

