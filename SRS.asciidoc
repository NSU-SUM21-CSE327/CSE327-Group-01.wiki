Software Requirements Specification
for
House Rental Management System
Prepared by
Md. Tarif Hossain Sarkar - 1610286042
B M M Bari - 1711384042
Sowad Ahmed Amit - 1731796642
North South University
Software Engineering (CSE - 327)
04, July 2021
i
Contents
Revision History 1
1 Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
2 Overall Description 4
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
3 Requirements 6
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
Appendices 9
A Glossary 10
1
Revision History
Revision Date Author(s) Description
1.0 25.07.2021 Md. Tarif Hossain Introduction
2.0 25.07.2021 B M M Bari Requirements
3.0 25.07.2021 Sowad Ahmed Description
2
Chapter 1
Introduction
Every house owner keeps a record of their tenants and rents on a ledger. Sometimes they don’t get accurate
results and it’s a very hard task to record everything accurately. Here comes our “House Rental Management
System” application. A user-friendly application and accessible from anywhere over the world.
1.1 Purpose
“House Rental Management System” is a web-based application. This application stores the information of
tenants, rent information of every month. Admin and user both can use this application. Everyone can search,
store and get information by having a Unique ID. Each ID / Person / User / Admin will have their own profile
with the sign-in ID so that the information can be secured. Today we are living in the first world where everyone
uses a device. Everyone uses software or application to store data and receive information. The world is
surrounded by software and applications.
1.2 Intended Audience
• Developers
• Project Testers
• Marketing Department
1.3 Intended Use
1. Developers:
Developers can use this SRS to easily understand what’s the project about, which part they should focus
more, which part to improve, find if there is any scope to add new features or function for any upgrade.
2. Project Testers:
Testers can use this SRS to test the software as per requirements. This will make the testing more
organised as from SRS testers can easily get the idea where to look and what error or bug they should
be looking for.
3. Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote and what
are the features of this project and how this features will help the clients or users.
Chapter 1: Introduction 3
1.4 Product Scope
Basically this web application is for the house owners who can easily store data and come up with a better
output or calculation at the end of the month also they can have the calculation total for the year also. It
will be similar as a portal for worldwide users. Anyone can create an account under one whole building or any
individual flats. Everyone will have an individual user profile.
Features for the application:
• Sign In - User can sign in in their existing account with email address and password.
• Sign Up - User can sign up / Create account using email address.
• User Profile – An existing user can update their information.
• Rent collection – An admin can only update the rent payment information. User can see if it’s paid or
unpaid.
• Tenant information – By searching with Unique ID (UID), anyone with an account can easily see their
information (Tenant Information)
• Utility bill - Monthly utility bill about can be found here, also it will have a status if It’s paid or not.
• Flat information – By entering flat ID, user/Admin can find the flat information (Such as Rent, SqureFeet,
Advance Payment, and Availability.
• Loan installment – Only admin can access to this feature and have the payment status and due amount.
1.5 Risk Definition
1. High Risk of security breach. As there will be stored lots of personal information anything can breach
the security system.
2. Too much users at the same time can cause server traffic.
4
Chapter 2
Overall Description
We are going to build a web based application that will provide the user friendly system of storing tenants
data. One or many admin can own the application for that it will have a admin profile. One building owner
can have this applications with his/her tenants profile. One flat owner can manage his/her monthly and yearly
expenses and store information against the flat he owns. This is completely a new product and we are going
to built it from scratch.
2.1 User Classes and Characteristics
There will be several kinds of users and their characteristics will be different according their user profile.
• User can be an Admin
• User can be a Building owner - who needs to manage his flats and tenants.
• User can be a flat owner - who needs to manage his own flats information.
2.2 User Needs
As we are living in digital era where everything is easy than before. Every house or flat owner has to manage
their own house, flats and the tenants also they have to pay utility bills, maintenance cost, security payments,
loan installment deposit, anything can be done by using this application. Which will be much more user
friendly and accessible to anyone
2.3 Operating Environment
Operating environment for the "House Rental Management System" is listed below.
• Operating System (OS): Any kind of Operating System which supports browsing.
• Database: MySql
• Server: Xampp
• Language: Php, Html, CSS
• Framework: Laravel
Chapter 2: Overall Description 5
2.4 Constraints
• We will be develop the web application in Php language.
• The developed system must work in client’s operating environment.
• We have to finish the project within 2 months.
2.5 Assumptions
• Users can read and write English.
• Users have devices that support internet service.
• Users have internet connection.
• Users are familiar with Web browsing and can interact with website.
6
Chapter 3
Requirements
3.1 Functional Requirements
1. As a user
I want to keep track on the rent
so that, i don’t loose the calculation and know my exact income from the house rent.
• User has to log-in/sign up for their individual profile.
• User will input their monthly bill with proper username/user id.
• Flat No. must me included.
• An email and confirmation message will notify the owner that user/tenants paid the house rent.
• A confirmation email and message will be given to the users.tenants that their bill is successfully
paid.
• There will be a verification from owner as this is an security issue. SSLCOMMERZ will be added
later.
2. As a user
I want to have the information of the tenants
so that, i can have the information and provide to the government officer if needed. (As per the
government security rule.
• Government issued new security rule on 2019 that every house owner have to provide their tenants
information to the police station.
• User must need to put their NID (if any) or Birth certificate, Valid Passport.
• There will be a form online with the Bangladesh police initial. Users must fill up the form according
to the rule.
• Owner will collect all the data and provide it to the police station via online.
3. As a user
I want to be able to pay the utility bills.
so that, In this pandemic situation or any situation users/tenants can pay their bill via online. No need
to go outside.
• SSLCOMMERZ will be added later.
• User will have to put their authentic and individual meter no.
• User have to select the billing month.
• Must put the total amount shown on the actual bill.
• User will get a confirmation message.
Chapter 3: Requirements 7
4. As a Owner
I want to be able to update and delete information. so that, We get the valid information of the tenants.
• Information is the most important and security issue on every purpose. This need to be secured.
• Only owner will have the permission to add delete or update any kind of information.
• Users/Tenants will apply for the change from their profile/portal.
5. As a user
I want to be able to have the information of my flats with all the facilities. so that, show them while i
give rent to the tenants.
• There will be a page of vacant flats.
• The list of the vacant flats will have all the required information.
• It will be visible publicly.
• If anyone wants to rent the house they can apply for a appointment with the owner from the vacant
information page.
• After the appointment if anyone interest to rent the flat he/she must fill up the rental form from
the rent page.
• After that the user/tenant will sign up for an account. or it will be automatic created when he do
the flat registration.
6. As a user
I can be able to pay monthly house loan installment and we be able to keep track on the statement of
loan to be disbursed.
• In Bangladesh most of the building is built by taking loans from the banks.
• There will be a statement of bank/personal that how much money do we have to pay to the bank
or already paid.
• Every month we will be able to pay the installment online as soon as we develop the SSLCOMMERZ.
7. As a owner
I want to be able to see the monthly and yearly income, So that, I can have the proper knowledge about
my income and show it to the income tax.
• Owner of the house/building/flat will be able to check the paid and unpaid house rents of every
months.
• Owner have to select month or year and the system will sort his search accordingly.
• Owner can comment on each flats house or building tenants.
• Owner can also notify anything in advance through that portal.
3.2 Non Functional Requirements
Performance Requirement:
• The system must no accumulate high numbers of users without any fault.
• Response to any kind of interactions must take no longer than 2 seconds to appear on the screen (If full
internet connectivity).
Security Requirements:
Chapter 3: Requirements 8
• System should be have secured database.
• Normal users could be read and write information only. They won’t be allowed to Edit or Modify any
existing information.
• Owners/Tenants must be go through confirmation to edit or change the personal information.
Error Handling:
• Operating system must handle expected or non-expected errors in ways that prevent loss in information
and long down time period.
Safety Requirements:
• System use mist not cause any harm to human users.
Appendices
9
10
Appendix A
Glossary
SRS: A software requirements specification (SRS) is a description of a software system to be developed. The
software requirements specification lays out functional and non-functional requirements, and it may include a
set of use cases that describe user interactions that the software must provide to the user for perfect interaction.