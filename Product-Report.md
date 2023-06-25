Link to Process Report: https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/wiki/Process-Report

Link to Testing Report: https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/blob/main/Testing.docx

Link to Jira Homepage: https://ggwp6311.atlassian.net/jira/software/projects/GC6/boards/1/timeline

Link to Project Demo Video: https://www.youtube.com/watch?v=LGnrq13yntk

Link to Website: https://travel-package-management.herokuapp.com/

**Login Details **

Agent Login: [aliceagent@gmail.com](mailto:aliceagent@gmail.com)/ aa

Customer Login: [customer@gmail.com](mailto:customer@gmail.com)/ aa

Scan QR code of Project: 

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/5c85d765-7181-4604-b6b0-aec2e70c0f1b)


## Introduction

** Problem Description**

The Concordia Travel business lacks an efficient and user-friendly system for managing travel bookings. Customers face difficulties in browsing available packages, creating custom packages, and managing their bookings. Agents also struggle to effectively manage packages, bookings, and customer accounts. There is a need for a centralized web application that streamlines the travel booking process, enhances customer experience, and improves agent productivity

** Proposed Solution**

The proposed solution is to develop a robust and user-friendly web application for the Concordia Travel booking system. **The application will address the following challenges:**

* Inefficient Package Management:
To tackle this, we will create a comprehensive package management system. This will involve creating classes to represent travel packages, flights, hotels, and activities. Agents will have the ability to create and modify packages, and customers will have an easy-to-use interface for browsing and searching available packages.

* Complex Booking Management:
We will develop a booking management system that simplifies the process for customers and agents. This will include classes for representing bookings, customers, and payment information. Customers will be able to create and modify bookings, while agents will have a centralized interface to view and manage customer bookings.

* Ineffective Agent Management:
To enhance agent productivity, we will implement an agent management system. This will involve creating classes to represent agents, reports, and notifications. Agents will have dedicated accounts with access to reports on bookings and revenue. They will also receive notifications for important updates or requests from customers.

* Lack of Custom Package Creation:
To cater to customer preferences, we will implement a custom package creation feature. Customers will have the option to select individual components, such as flights, hotels, and activities, to create personalized travel packages. The system will calculate the total cost based on the selected components.

* Inadequate Payment Processing:
To ensure secure and efficient payment processing, we will integrate a reliable payment processing API, such as STRIPE. This will enable customers to submit their payment information securely, and the system will handle the payment process seamlessly.

* Insufficient User Account Management:
To ensure a smooth user experience, we will develop a user account management system. This will include creating classes and functionality to manage customer and agent accounts. Security measures, such as encryption and secure authentication, will be implemented to protect user accounts and sensitive information.

By implementing these solutions, the Concordia Travel web application will provide an intuitive and efficient platform for customers to browse, book, and manage travel packages, while empowering agents with effective tools for managing bookings, packages, and customer accounts.


## Project Approach & Technology:

**Approach - Agile methodology**

Agile method encourages flexibility by embracing change and allowing for it during development. Agile acknowledges that plans may change and promotes agility throughout the development process, in contrast to traditional waterfall methodologies. The project timeframe or deadlines may stay fixed, despite the fact that changes to the plan are possible. Agile places a strong emphasis on visibility, which is one of its main benefits. Agile approaches increase development process transparency, giving stakeholders a better grasp of the project's status, difficulties, and impending deliverables. This transparency promotes efficient collaboration between team members and stakeholders and allows for quick decision-making. In conclusion, Agile methodology's built-in flexibility and emphasis on visibility support its efficiency in supporting collaborative development practices and handling changing project needs.

**Version Control Software**

In order to facilitate efficient developer communication, we have selected GitHub as our version control system. Developers may quickly share their code with others and commit their modifications by utilizing GitHub, providing easy access and collaboration. The ability for both frontend and backend developers to work separately on their respective areas without worrying about how to share their code modifications with others is a key benefit of using GitHub. Each developer can upload modifications to GitHub, which streamlines cooperation and allows for seamless integration of various project components. We can learn a lot about the development process from GitHub. We can keep track of and see all the changes made to our codebase, which helps us comprehend how each component is doing and how long it took to create.

**Project Management Tool**

We have used Jira as our Project Management tool. Jira's strengths lie in its robust issue tracking, Agile support, customization options, integration capabilities, collaboration features, reporting capabilities, and scalability.

**Spring Boot as a Backend** for a Travel Booking System: This repository contains the source code of a travel booking system built using Spring Boot as its core backend technology. The Spring Boot based backend system provides robust, scalable, and maintainable solutions for travel booking platforms, allowing easy management of vast data sets, such as available flights, hotels, car rentals, and other travel services.

**System Overview:** The travel booking system is designed to handle multiple travel-related tasks, from finding available services to handling bookings, payments, and user profiles. It is a RESTful API service using HTTP methods to manipulate data and follows a Microservices architecture to enable separate functionalities to work independently while communicating seamlessly.

**Key Features:** Microservice Architecture: The system follows a microservice architectural design, ensuring that each service is independently deployable, scalable, and allows for easy maintenance and upgrades. Spring Security: To ensure secure transactions and protect sensitive customer data, Spring Security is integrated to handle authentication and authorization. Spring Data JPA: To manage the database operations, we use Spring Data JPA which simplifies the data access layer by reducing the amount of boilerplate code. Database Connectivity: This system uses MySQL as the primary database, owing to its reliability and scalability. PostgreSQL and MongoDB options are also available. Centralized Configuration: With Spring Cloud Config, the system allows centralized configuration, making it easier to manage environments. API Documentation: Postman has been incorporated to manage and test APIs, thus aiding in easier understanding and testing of the APIs. Docker Support: The system is Docker-ready, making it easy to containerize and deploy across various environments.

This repository contains the frontend source code of our travel booking system built using React and JavaScript. The system leverages React's component-based structure and the dynamic nature of JavaScript to deliver a fast, seamless, and interactive user experience.

**System Overview:** The travel booking system is a single-page application (SPA) that provides users with an intuitive interface to search for flights, hotels, car rentals, and other travel-related services. It communicates with a RESTful backend API to fetch and update data, providing real-time feedback to users.

**Key Features Component-Based Structure:** React's component-based architecture promotes reusability, efficiency, and maintainability. This project follows this principle, breaking down the UI into reusable components.

**State Management:** Redux is integrated for managing application state, ensuring predictable behavior and easy testing. It helps to maintain data consistency across the system.

**Dynamic UI:** JavaScript, coupled with React, allows for a highly dynamic and responsive user interface. It ensures a fast, efficient, and seamless user experience.

**Routing:** The React Router library is used for managing navigation and rendering components in the application.

**Asynchronous API Calls:** The application uses Axios for asynchronous HTTP requests to the backend. This allows for non-blocking operations and improves user experience.

**Styling:** The system is styled using a combination of Bootstrap and custom CSS. It follows a mobile-first approach for responsiveness across different screen sizes.

### Snapshots:

**Frontend**

* Booking Component

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/8266723c-3c39-4020-b3d6-72c522e47653)

* Flight Component

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/b30583bb-391e-4567-8e97-5fbe2395720c)

**Backend**

*  Booking Controller

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/6e992c4f-28b5-4154-b961-82c41cb8ecf0)

* Flight Controller

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/076d3135-15d9-4e0d-9772-dbdfea95bd51)

**Database**

* ER Diagram

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/6466765e-357e-481f-b689-4c1228bcff19)

* Booking Table

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/d28c7eab-6923-49ea-8786-a8dddff83ad8)

* Travel Table

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/becd23f6-8441-4110-b809-d68aa632b933)

* User Table

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/c7abd0c8-3a47-4958-a0f5-5ae9d1d72745)

* Flight Table

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/2ff41a34-606e-4a63-a194-7645d5cb88d3)

## User Interface

* Agent Homepage

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/8dcc5138-ca49-4176-a693-c95796fbaefd)

* Booking History Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/328f0217-05ec-4b47-9dfc-c971e8a1b090)

* Create New Package

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/a1af0589-8ee3-495c-b9de-114fac6637da)

* Filter Package

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/874d5415-76f6-490c-8102-8bbf26f27641)

* Flight Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/6d3b2937-45cc-4239-8984-73eeaf709fb8)

* Login Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/91825239-1b37-47a6-88e5-c6214b0d3b4e)

* Sign Up Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/eb97157a-a1f8-4235-9cfd-0c05d2d5cde8)

* Revenue Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/aae0c66b-aabf-4635-a45c-53c03089138a)

* Landing Page

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/e0f059db-8be6-4c9c-b729-0157983e857d)

* Footer

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/e3919618-b60d-4890-bc89-e7bb1336fc15)

Stripe Payment:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/d4097e49-7d7e-4ec7-b192-584162e80736)

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/17027347/eef361d3-d8e4-4e3d-bb5e-3806ab09744d)

## Class Diagram

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/5ad1cb04-a679-4697-85f8-c13e6fd927b9)

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/5e4d3aa2-0a7c-4df9-baab-cc09c989cd2e)

## Classes

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/ceb58c52-1b86-4688-9aca-6f574157ea83)

## System Context Diagram

<img width="500" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/f998f580-b42f-45db-b565-afcd2e14d537">

## Use Case Diagram

<img width="600" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/dca1f5c8-1df4-465f-a5ae-1dcc9c2355dd">

## Deployment Diagram

![WhatsApp Image 2023-06-20 at 23 28 27](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/ad319ac6-77d5-4669-b9c5-5dac020a3860)

## Functional Diagram

<img width="600" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/98d93be8-483f-405c-b80d-8f5a17f77803">

## Full Stack Architecture 

<img width="600" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/1bdc2433-04da-4cc2-8d95-3a8e0fcdbcac">

## Design Pattern

<img width="600" alt="image" src="https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/8c897d2d-11d7-4a85-b7df-173e0150eacb">

## Sequence Diagrams

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/7524b1fb-ed6c-4cb0-94ce-fd272f3a1a15)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/02a60753-f60a-4887-bd5f-e8102b64b886)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/a930cbc0-e21b-4ab2-940f-0e6f9f5fdacc)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/c150ad6b-db84-45d9-8662-6921278fbe0a)
![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/ea1c82e2-791e-4be9-9d56-676956ae109c)

## Activity Diagram

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/273d432e-b64c-4425-b87a-92813c955f55)

## Wireframes

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/8fda394b-dd39-4e78-84f8-1c92aa43c7fc)


## JIRA Logs:

Epic 1:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/af351568-fa97-46a6-a4f0-b96cc23806b8)

Epic 2:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/00b615f0-076d-4df0-a8d4-ccd4e69b97e2)

Epic 3:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/a2a82551-5729-4c39-871e-556d06c4cfe8)

Epic 4:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/1e919ec8-e029-4084-83c6-558279945e73)

Epic 5:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/1b2445ba-e147-4ff5-8914-327bfaca61d9)

Epic 6:

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/cc427d72-09a8-41a6-80ca-c605f9068b98)


## Burn Down Charts:

**Sprint 1**

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/993e15f0-c667-4381-a304-e8c2eb193f86)

**Sprint 2**

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/445a1f94-0294-41d2-ab7c-a2f31aafebc4)

**Sprint 3**

![image](https://github.com/SraddhaBhattacharjee/COEN6311AA_GGWP/assets/41250046/47dd4428-2d83-4fb4-8ae6-248d65259efb)



