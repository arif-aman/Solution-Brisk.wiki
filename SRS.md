

CSE 327, Summer 2020

Software Requirements Specification

For
Solution Brisk
Prepared by:
Group 07
Nafiz Pervez (161 2482 042)
Arif  Billah (163 1256 042)
M S Arifin Khan Ahee (142 1068 042)
Mir Md. Moshiu Islam (163 2376 642)


CSE 327, Summer 2020
North-South University, Bangladesh.









Dhaka, July 25, 2020


Contents

1.	Introduction 										2

1.1.	Purpose 									2
1.2.	Intended Audience								2
1.3.	Intended Use									2
1.4.	Product Scope								        2-3

2.	Overall Description									3-5

2.1.	 	User Classes and characteristics 				        3
2.2.	 	User Needs								4
2.3.	 	Operating Environment							5
2.4.	 	Constraints 								5
2.5.	 	Assumption 								5

3.	Requirements										6-10

3.1.	Functional Requirements 							6
3.2. 	Non-Functional Requirements 						        9

<!-- Start --> 

Chapter1
Introduction
1.1	Purpose
The purpose of this project is to provide a web application that is finding out the car service providers (workshops). There have different services such as Home services, instant road services (for those who stuck on-road), mostly Premium workshops services, and so on.

1.2	Intended Audience
This project has been implemented under the guidance of our course instructor. This project is a prototype for the solution of your car's problem, and it is restricted within the developers and admin.

1.3	Intended Use
From the perspective of our country Bangladesh, we are now growing so fast, and we are also using the technologies in everyday life. So, we are trying to provide hassle-free life for the car owners. Besides, our company provides specially trained workshops services. So, this project is useful for Our Company and as well as to the customers. 

1.4	Product Scope
From the project purpose, the idea of "Solution Brisk" comes in. The workshop owners can register with our webpage to provide their services through our website.  On the other hand, customers can visit our website without login, but to get the demanded services, they need to sign up and then log in. Then customers will choose their selected area to get the services. After choosing their selected area database will show them different categories of workshops in that area. Customers will see different types of workshops, such as the Premium category and Normal Category. The type will be based on customer satisfaction, reviews, ratings, and also the best service provider of the country. After seeing the details, the customer will select a workshop, and then they will get a list of services lists provided by the service provider(workshop) owners and also by us. Then customers will select the services they need, and they will get an appointment based on availability. 
Benefits of our company: 
	Save Money on Market Costs
	Easy to Use and Update
	An efficient way to Promote Business 
	Easier to Educate Customers Residing at Different Locations
How will we Earn: 
	By providing services, we will have our percentages from the workshop owners
	By selling Parts of cars and Accessories 
	From Sponsors by Showing their Advertisement on our website 
Benefits of Customers:
	No need to hassle to get the appointment of workshops
	No bargaining with the service providers
	Can compare workshops by customer reviews and ratings
	Saves time and money
	Gets the premium quality services assurance without any hassle 
	Owners of cars can place the service order and track every step without present there

Chapter 2
Overall Description
2.1.	User Classes and characteristics:
There are three user classes in our system-Admin, Service Provider, Customer.
Admin:
Admins are allowed to maintain the entire system. They also have control and knowledge of the entire system.
Admins can be able to:
-Add/Delete a new post.
-Update new post
-Should be provided many packages
-Admins can access all profiles and they can deal with the customer service order. 
Service Provider:
If a service provider joins our system, they need to submit a required form and if it is confirmed by admins then the service provider can join our system and admins create his/her profile.

Customer:
customer should be able to do the following functions:
-Customers should be able to see post, see service provider profile, see the latest photos and packages but they must log in first.
-Customers can hire a service.
-customer can like or comment on any post
-customer can give a rating for the provided service
-Customers can get a serial in the service providing outlets.


2.2 	User Needs
A customer need is a motive that prompts a customer to order a service of our system and our system provides
better service.
Once a consumer lands on our website, some simple things can help:
-Website usability: Make sure website provides an easy and seamless experience
-Customer reviews: Users love to know that there are other satisfied customers so make sure they know that.
-Functions: Function can help a customer to generate an idea about our website.
-Features: How functions are implemented. Some user has strong preferences they feel they need. Our system has simple features so that customers should easily select a service or hire a service provider.
-Information: Customers should need the information to order a service or hire the service provider of our systems. So, they must need to know about service costs, photographer information before ordering any service or hire a provider. Our system provides this information.




2.3 	Operating Environment

Operating environment for the Solution Brisk is listed below:
-distributed database
-operating system: Windows
-database: PHP, JavaScript

2.4 	Constraints

These might include:
-The system should be developed using PHP platforms for the backend.
-The system should be run on the Windows system.
-The system should be developed using technologies like HTML, CSS, BOOTSTRAP, AJAX, MYSQL, JAVASCRIPT for frontend.
-These systems have limitations if a customer wants to rate, comment, or order service. Customers must need to register for our website. Then the customer should rate, comment, or order service and also see the car service provider profile.
-From the database, all car service point profile has a dynamic website. So, the customer must need to clicks on the profile to know about the details of the service provider and also hire a provider.
-Admins can regulate bad comments and also delete the post. 

2.5 	Assumptions
Let us assume that this is distributed in our system and it is used in the following application:
-We get a review of the service center. So, if any car service provider leaves from our package system then we can choose another service center from a customer review.
-Package car services and single car service profile pages had on the same page. So, users can compare among service providers. Furthermore, they can send a text to an admin.
-On the home page, all features links we will provide in different ways, so the user can find out features easily.


Chapter 3
3.1. Requirements 

3.1.0. Functional requirement 1.0
ID: FR0
Title: User Login/Login -Web Application
Description: As a user, I want to login/logout in the web application, so that I can enjoy the service of this application.
Confirmation: 
•	User has to click the login panel to get to a separate page, where he’s to write his username and password to log in the web-application.
•	User can also log in by clicking the Google login option panel to login by Google ID.
•	User can also log in by clicking the Facebook login option panel to login by Facebook ID.
•	User can also click the Register/Sign-up button to register to use the application. 
•	User can also abort the whole login process by clicking the default back or return button of the browser or by clicking the logo at the top. 
•	User can also log out by clicking the logout button at the top right of the page.
 

3.1.1. Function requirement 1.1
ID: FR1
Title: User Registration - Web application
Description: As a user, I want to register for a create a personal account, so that I can quickly register form to the web application. The user must provide the first name, last name, email address, and password. Furthermore, the user must confirm their email and password
Confirmation:
•	Success – registered account and refer to login page
•	Your registration successfully.
•	Failure – display message:
a)	“Email address in the wrong format”
b)	“Your email address Don’t match, please try again”
c)	“Your Password Don’t match, please try again”
d)	"You can’t blank your email"
e)	"You can’t blank your password"
f)	"Password must character 5-32 space"

3.1.2. Functional requirement 1.2
ID: FR2
Title: User Search – Web Application.
Description: As a user, I want to look up for the Best-selling, Promotional, Authentic services, so that I can quickly decide my service choices.
Confirmation: 
•	User has to click the Best-Selling, Promotional, Authentic service panel to see the best-selling, Promotional, Authentic services at that moment. 
•	User can access to each service separately to know the details.
•	User can add this service to his cart.
•	User can confirm the service order from the cart and going to have a notification on that.
•	User can also remove the service from the cart and also bookmark the service for later.
•	User can get a serial schedule from that service center to take his vehicle.
•	Users can also communicate with than by making an appointment. 


3.1.3. Functional requirement 1.3
ID: FR3
Title: User Emergency Service-Web Application.
Description: As a user, I want to see emergency services such as ambulance, urgent delivery, etc., so that I can help myself in times of need.
Confirmation:
•	User Can Have emergency services by clicking the emergency option on every page of the web application.
•	Use can urgently communicate with the nearest pickup service, or maintenance store to pick his car, or ambulance service to transport a patient. In every time of emergency. 
•	Use can avail the emergency service without any registration or any time killing ad. 


3.1.4. Functional requirement 1.4
ID: FR4
Title: User Tips/Suggestion-Web Application.
Description: As a user, I want to know some tips to simply take care of my vehicle and also have some suggestions, so that I can keep my vehicle environment clean and anti-bacterial condition.
Confirmation:
•	Users can simply know about the Tips and Suggestions by scrolling down on every page.
•	User can have full access to the whole Tips and Suggestion page by clicking the panel below the page.
•	Users will have access to different tips for every season and weather.

3.1.5. Function requirement 1.5
ID: FR5
Title: User Payment - Web application
Description: As a user, I want to pay by credit card/other financial service order, so that I can easily send to money.
Confirmation:
•	User wants to pay using a new payment method, click the New Payment Method.
•	For a specific payment method(credit/debit/bkash) in the Amount to Charge field, enter the amount that the customer wants to pay by using the payment method.
•	Click Confirm., The order is confirmed and the Order Summary screen is displayed
•	Users have the priorities to use multiple cards and save the card information.
•	If the user does not have sufficient balance in the card, he can pay the rest of the bill by cash on delivery service. 



3.1.6. Function requirement 1.6
ID: FR6
Title: User Home Service-Web application
Description: As a user, I want to service nearby center so that I can easily decide my home 
service.
Confirmation:
• Users have the facility of the rich map provided by Google.
• Some locations will be identified by customizing a fixed range of local areas.
• It will easily help him/her out to find a near home service.
• User Have the facility to look at the price of each service cost and working time of that specific service. 
• There is an available discount for the registered member of this app.

3.1.7. Functional requirement 1.7
ID: FR7
Title: Rating and comments
Description: As a user, I want to review order so that others can see the reviews of choosing orders.
Confirmation:
•	As a user, I have to find which service I take and click on it.
•	Then the user has to find the review section and click on it.
•	Then the user can rate that by 5 circles and click on the comments box.
•	User can comment on the comments box of which services users take from here.
•	When finished the writing comments then click on send.
•	Then every user can see the rating and comments on our website

3.1.8. Function requirement 1.8
ID: FR8
Title: User Rental Service-Web application
Description: As a user, I want to Rent a car, so that I can easily go to my destination.
Confirmation:
•	User can the car rent service simply by clicking the Car Rent panel from the homepage.
•	User can rent time costing by depending on the time.
•	Registered users can enjoy a discount while renting a car.
•	User will have a priority to rent a car for the whole day packaging system.
•	User can be assured about the car info and driver info right after confirming a rental service.






3.2 	Non-Functional Requirements
3.2.1. The performance-This system can work very fast, and it has a better design to get better performance at peak time.
3.2.2. Safety-Safety issues are important for every system. Our system ensures that customer data should be hidden.
3.2.3. Security-This is essential to the level of security.
3.2.4. Quality-It is one of the best platforms to order service at a reasonable price and also ensure the best quality.
3.2.5. Availability-The system should be available at all times.
3.2.6. Usability-The system should satisfy the maximum number of customer needs.
3.2.7. Reusability -This system can be reused in another application.
3.2.8. Maintainability-Customers' orders should receive the correct and proper way.
3.2.9. Search-Defining how quickly the system will return a search result.
A non-functional requirement will define how well it will display the functional behavior.
Benefits of non-functional requirements:
-Fewer bugs
-Better speed and performance
-Better code quality
-Better security

<!--END-->