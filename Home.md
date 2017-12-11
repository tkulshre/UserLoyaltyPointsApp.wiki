# Welcome to the UserLoyaltyPointsApp wiki!

Framwork: Spring Boot

DB: HSQLDB - Using In-memory Relational database

Schema file: schema-hsqldb.sql

Dependency: javax.mail for email validation

Caching: Using two caches for faster lookup
1. cache: emailId -> amount
2. transferCache: emailId -> List of steps where 0 is remove, 1 is add followed by amount (E.g 1,10,0,5 = Add 10, Remove 5)

Run:
1. Download the project on local box.
2. Open the project in terminal
3. Make sure you have maven installed
4. Main JAR file: testuser-0.0.1-SNAPSHOT.jar
5. Do 'mvn package && java -jar target\testuser-0.0.1-SNAPSHOT.jar'

APIs:
1. /add

Takes 3 parameters 
First name and Email are mandatory, last name is optional. 
Validates parameters.
Add the data in cache and DB with 0 points.
Further adding same emailID will not be successful as user already exists.
http://localhost:8080/add?firstName=Tk&lastName=Kul&email=tk1@gmail.com


2. /listAllUsers

List All user information from DB
http://localhost:8080/listAllUsers


3. /transfer

Takes 3 parameters 
Email, action and amount
Action 'remove' will result in delete of amount if sufficient points are there, otherwise an error message will come.
Action 'add' will add the amount of points to user profile and update cache and DB.
Both operations also update Transfer table with '0' as remove and '1' as add with amount as next entry
http://localhost:8080/transfer?email=tk1@gmail.com&action=add&amount=5


4. /listTransfer

Takes one parameter
Email
Tried to get data from cache or DB.
Actions are stored as a String in DB and ArrayList<Integer> in the cache. 
E.g: 1,10,1,25,0,5 -> Add 10 POINTS = 10 Add 25 POINTS = 35 Remove 5 POINTS = 30
http://localhost:8080/listTransfer?email=tk1@gmail.com


Assumptions: emailId is used as primary identifier for a user and not UserID at the moment.