## Table of Contents

* Product Goal
* Sprint Goal 				
* Meeting Logs							
* User Stories and Backlog
* Main Use Cases with Basic and Alternative Flows					
* Overview of the System			
1. Backend 
2. Frontend
3. Database

* System Architecture 
1. Functional View
2. Deployment View

* Diagrams
1. System Context Model
2. Use Case Diagram
3. Wireframes for Main Use Cases
4. Class Diagram

* Burndown Chart						
* Manual Tests												
* Sprint Retrospective						
* Future Sprints	

## Product Goal: 

The high-level goal of this project is to create a user-friendly web application for a comprehensive travel booking system that enables customers to effortlessly browse, customize, and book travel packages encompassing flights, hotels, and activities.

## Sprint Goal:

Agent Management:

* Create a class for representing agents.
* Implement functionality for managing agent accounts.
* Develop classes for representing reports and notifications.
* Implement functionality for viewing reports on bookings and revenue.
* Implement functionality for sending notifications to customers and agents.

Custom Package Creation:

* Implement a user interface for selecting individual components (flights, hotels, activities) for custom packages.
* Develop functionality for calculating the total cost of the custom package.
* Implement storage and management of custom packages.


## Meeting Logs:
<img width="571" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/4db2f1f7-52ba-494b-9cbf-08b685193dfc">


## Effort (Hours)

<img width="819" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/392d17d7-e8fe-4f74-b73d-c8e32c10e285">


## User Stories for Sprint 2

**Epic 3**

<img width="666" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/186ee5c6-f517-48ef-9047-071596c2f136">


**Epic 4**

<img width="666" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/73d23002-6ceb-40f1-971d-82262d579644">

JIRA Logs of User stories

![E3](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/133831425/68c8f224-399d-43cb-a009-46d65d555019)

![E4](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/133831425/c85b5945-8bec-4871-9edc-b52faf3a76e3)

## Main Use Cases with Alternative Flows:

Use Case #1: Browse Available Travel Packages

Basic Flow:
1. The customer accesses the travel website.
2. The customer navigates to the travel packages page.
3. The system displays a list of available travel packages.
4. The customer browses through the available travel packages.
5. The customer selects a travel package to view detailed information.
6. The system displays detailed information about the selected travel package.

Alternative Flow:
None for this use case.


Use Case #2: Search for Specific Travel Packages

Basic Flow:
1. The customer accesses the travel website.
2. The customer navigates to the search bar.
3. The customer enters search criteria (destination, duration, price range, etc.).
4. The system displays a list of travel packages that match the entered criteria.
5. The customer selects a travel package to view detailed information.
6. The system displays detailed information about the selected travel package.

Alternative Flow:
A1. If no packages match the search criteria, the system informs the customer and suggests trying different criteria.


Use Case #3: Create New Travel Packages

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to the "Create New Travel Package" section.
3. The agent inputs the details for the new package, including flights, hotels, and activities.
4. The agent saves the new travel package.
5. The system confirms the creation of the new travel package and adds it to the database.

Alternative Flow:
A1. If the agent enters invalid information, the system shows an error message and prompts the agent to correct it.


Use Case #4: Modify Existing Travel Packages

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to the "Modify Travel Packages" section.
3. The agent selects a travel package to modify.
4. The agent updates the details of the travel package.
5. The agent saves the modified travel package.
6. The system confirms the modifications and updates the travel package in the database.

Alternative Flow:
A1. If the agent enters invalid information, the system shows an error message and prompts the agent to correct it.


Use Case #5: Create a Booking

Basic Flow:
1. The customer accesses the travel website.
2. The customer selects a travel package.
3. The customer clicks on "Book Now" button.
4. The system asks the customer to input necessary information for booking.
5. The customer inputs the information and confirms the booking.
6. The system creates the booking and sends a confirmation message to the customer.

Alternative Flow:
A1. If the customer input invalid information, the system shows an error message and asks the customer to correct it.


Use Case #6: Modify or Cancel a Booking

Basic Flow:
1. The customer accesses the travel website.
2. The customer navigates to their bookings.
3. The customer selects the booking they wish to modify or cancel.
4. The customer makes the necessary changes or clicks on "Cancel Booking".
5. The system updates the booking information or cancels the booking and sends a confirmation message to the customer.

Alternative Flow:
A1. If the selected booking is not modifiable or cancellable due to the travel package's policy, the system informs the customer.


Use Case #7: View and Manage Customer Bookings

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to "Manage Bookings" section.
3. The agent views the bookings and can modify or cancel them as requested.
4. The system updates the booking information or cancels the booking and sends a confirmation message to the agent.

Alternative Flow:
None for this use case.


Use Case #8: Generate Booking Reports

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to "Reports" section.
3. The agent selects to generate a booking report.
4. The system generates a report displaying number of bookings, revenue, and other metrics.

Alternative Flow:
None for this use case.


Use Case #9: Create and Manage Agent Accounts

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to "Manage Agent Accounts" section.
3. The agent creates new accounts or manages existing ones.
4. The system updates the agent account information and confirms the changes to the agent.

Alternative Flow:
A1. If the agent inputs invalid information, the system shows an error message and asks the agent to correct it.


Use Case #10: View Reports on Bookings and Revenue

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to "Reports" section.
3. The agent selects to generate a booking and revenue report.
4. The system generates a report displaying booking details and revenue metrics.

Alternative Flow:
None for this use case.


Use Case #11: Receive Notifications about Bookings and Cancellations

Basic Flow:
1. The system detects a new booking, modification, or cancellation event.
2. The system sends a notification about the event to the agent.
3. The agent receives and reviews the notification.

Alternative Flow:
None for this use case.


Use Case #12: Manage Customer Accounts

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to the "Manage Customer Accounts" section.
3. The agent selects a customer account to manage.
4. The agent updates the personal information or handles account-related requests.
5. The system updates the customer account information and confirms the changes to the agent.

Alternative Flow:
A1. If the agent inputs invalid information, the system shows an error message and asks the agent to correct it.


Use Case #13: Create a Custom Travel Package

Basic Flow:
1. The customer accesses the travel website.
2. The customer navigates to the "Create Custom Package" section.
3. The customer selects individual components (flights, hotels, activities) for the package.
4. The system generates a summary and total cost of the custom package.
5. The customer confirms and saves the custom package.

Alternative Flow:
A1. If the customer selects incompatible components (e.g., overlapping flight and activity times), the system shows an error and suggests changes.


Use Case #14: View Total Cost of Custom Package

Basic Flow:
1. The customer accesses the travel website.
2. The customer navigates to their custom package.
3. The system displays the total cost of the custom package, including the prices of selected components and any additional fees.

Alternative Flow:
None for this use case.


Use Case #15: Store and Manage Custom Packages

Basic Flow:
1. The agent accesses the travel management system.
2. The agent navigates to the "Manage Custom Packages" section.
3. The agent views and manages the custom packages created by customers.
4. The system updates the custom package information and confirms the changes to the agent.

Alternative Flow:
None for this use case.

## Backend

Model
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/4c8f1dc8-0fdd-4cc5-86f5-6eb39730e033)

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/4d721afa-d849-4276-ba3f-320ea5e76dfc)

Controller
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/7f564962-b156-4d59-9a15-89326cdaecd4)

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/705fb657-4eb4-4ad9-bf4b-68b8a1776515)

## Database
Travel Package
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/525ebcb9-29df-40f8-b482-bfe1d78d2a04)

Flight
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/c7bfe901-9ca6-471b-a4e9-b2fdfdc09972)


ER Diagram

![dd](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/d7cbd9ce-5d30-4a1a-aad6-b994b11665f5)

## Frontend
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/da5f8a8c-ba3f-4884-b274-7d6cc963a69d)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/646ffd33-cf79-4b28-b6e6-474a81d46716)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/ab1a5aff-40e3-4dcc-a5f8-10928953326e)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/3107025b-5e3a-4cc9-b9b0-85372f4f5802)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/59a3dfe6-efb4-4c71-be13-8eff77738843)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/ae847685-2a32-427f-9c4b-d4fa54224121)



## System Architecture

1. Functional View

![Fucntional View](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/0e8e86d3-c788-4d35-8b87-9b54a06f9212)

2. Deployment View
![Untitled](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/d130364d-4398-4606-a2bb-8d161a870535)

3. Design Pattern View
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/2d1330c6-5884-4be7-af24-1d71dc69dfc0)

4. Full Stack Architecture View
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/0d6d7865-9afc-4766-a065-c0d9c047193d)

## Diagrams

1. System Context Diagram

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/da25151e-94fa-42df-bc26-01549db51969)

2. Use Case Diagram

<img width="625" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/21d1fd82-9556-429a-9d5d-b096df1b3ed0">


3. Wireframes of Functionalities implemented

![coen_wireframe drawio](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/c0a79a95-0360-4eee-913a-cce60422589d)

4. Class Diagram 
he structure and connections between the classes in an object-oriented system are shown in a class diagram. In the below class diagram, we have shown the relationship between the booking module, travel module, and user module. The associations between the module repositories are also depicted.
![Class Diagram](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/a46e4185-4970-467b-be57-94d918d9d0c3)

Each class’ attributes and methods are clearly defined in the below diagram. There is a table per class with the necessary characteristics of each class.
![Class Diagram2 (1)](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/c0a8f230-5f54-46a5-ad93-08fa3eb3c952)
![1 - Copy](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/7cc59b6a-7730-4c3d-a281-82dd0a354751)

## Burndown Chart
![Burndown chart](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/99949870/afca6155-885f-4cc0-8796-6245e8fbd4e1)


## Manual Tests:
1.

![Screenshot 2023-06-07 031635](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/e2687a05-34fb-4420-b6d0-9fe462ccfdd2)

2.

![Screenshot 2023-06-07 031904](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/ba74ae69-b879-470e-aae8-48a0594d5f1e)

3.

![Screenshot 2023-06-07 031934](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/23c833b9-b91b-4f24-b320-faf88ef24741)

4.

![Screenshot 2023-06-07 031948](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/46e90181-de75-42f9-a49b-b22c0ca101d8)

5.

![Screenshot 2023-06-07 032001](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/93d0338c-39d7-49a3-8d74-590362fa1d34)

6.

![Screenshot 2023-06-07 032014](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/c1406f0c-8f2f-4ed6-9470-e5bd65917791)

7.

![Screenshot 2023-06-07 031920](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/d22dc4db-5e96-479d-a239-a96c5e4f6754)


## Sprint 2 Retrospective

➔ With 14 story points, we achieved our Sprint milestone without skipping a single user story. It was determined as a result that the planning and assessment were fairly accurate.

➔ We had no Backlogs from Sprint 1, which further contributed to us reaching our Sprint 2 goal on time.

➔ Early and frequent communication among team members was facilitated by regular SCRUM sessions. Team members could discuss stuck tasks in SCRUM meetings, which helped us identify issues early and address them when they were not serious.

➔ The implementation manager played a significant part in the development process. The Scrum Master and Support Manager helped with allocating tasks and time to each member. The Quality Manager coordinated between team members to ensure all deliverables were delivered on time.

➔ We had teammates who were already familiar with the technologies used in the project. With the proper guidance from each other, we completed our assigned tasks.

➔ All of the team members benefited from the planning meeting where we assigned ourselves tasks based on our skills.


## Future Sprints

* Implement Basic Payment Processing Functionality

1. Integrate the selected payment processing API (e.g., STRIPE) into the system.
2. Set up the necessary configurations and credentials for the API integration.
3. Develop the backend logic to securely capture and store customer payment details.
4. Implement the API calls to initiate payments and handle responses.
5. Test the payment processing functionality with sample transactions to ensure proper integration and functionality.

* User Registration and Authentication

1. Implement the user registration functionality, allowing customers and agents to create new accounts.
2. Develop the login and authentication process, including password hashing and secure session management.
3. Implement password reset functionality with appropriate security measures, such as email verification or security questions.
4. Test the user registration and authentication processes to ensure proper functionality and security.

