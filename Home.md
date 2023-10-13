Software Requirements Specification Document

## Introduction
### Purpose: 
IE Bank is a user-friendly banking application designed to simplify the account creation and management process, catering to a global audience.
### Features and Capabilities:
#### Easy Account Setup: 
Users can swiftly create bank accounts by providing their name and selecting their preferred currency (euros or dollars) and country.
#### Currency and Country Flexibility: 
IE Bank offers currency choice to accommodate users from different regions.
#### Account Deletion: 
Users have the option to easily delete their accounts, enhancing transparency and user control.
#### Account Editing:
Users can easily edit the name of the account at any point in time. 
### Objectives:
#### Accessibility: 
Make banking services accessible to a wide demographic, including newcomers to banking.
#### Efficiency: 
Streamline account creation for a hassle-free experience.
#### Choice: 
Allow users to select their preferred currency and country.
#### Transparency: 
Enable account deletion for user empowerment.

## Constraints - ?


## General System Description
### System - 
[Constraints and Assumptions: assumptions about the technology stack.(instead of actual user acceptance test, we're going to be using smthg else.)]

IE Bank caters to a diverse set of users to ensure a seamless and compliant banking experience. IE Bank enables quick account creation, currency choice (euros or dollars), and easy account deletion, providing users with a seamless and flexible banking experience.
Stakeholders in the IE Bank project include users seeking efficient banking services, administrators responsible for system maintenance, regulatory authorities overseeing compliance, and developers dedicated to software development and maintenance.

b. System Architecture Design - ?

c. Release Strategy and Environments Design
Releasing Strategy : version control
Environments : Detail the environments that will be used for development, testing, and production.
Deployment Procedures: Outline the procedures for deploying the software from one environment to another. Describe any automation or tools that will be used in the deployment process.

## Functional Requirements 
### User Account Creation: 
The system must allow users to create accounts by providing their name, selecting their preferred currency (euros or dollars) and country.
### Currency Selection: 
Users should have the option to choose between euros and dollars as their primary currency during the account creation process.
### Country Selection:
Users should be able to choose the country that they're from. 
### Account Deletion: 
The software must enable users to easily delete their accounts, ensuring a user-friendly process.

## Interface Requirements
### User-Friendly Account Creation: 
Intuitive interface for quick and hassle-free account setup, including name input, currency selection (euros or dollars) and country input.
### Editing the Account:
Users should, at any point be able to edit the name of the account.
### Account Deletion: 
A straightforward interface for users to easily delete their accounts when needed.
### Cross-Platform Compatibility: 
Ensure IE Bank is accessible and functions seamlessly on various devices and platforms.

## Non-functional Requirements
a. Systemic maintenance and support - describe maintenance and support requirements.

## Software Modelling
### Use Case and Sequential Model

### Class Model
The software system employs an Object-Relational Mapping (ORM) approach, utilizing the SQLAlchemy library in Python. One of the key entities within the system is the 'Account' class. The 'Account' class is central to the system's functionality, representing user accounts and financial data. It includes attributes such as 'name,' 'account_number,' 'balance,' 'currency,' 'country,' 'status,' and 'created_at.' Of the mentioned attributes, 'name','currency' and 'country' would be entered by the user, while the others would be taken care of the system. The account number is produced by the system, the default balance is 0, and the 'created_at' records the date and time that the user created the account. These attributes are crucial for managing and tracking user account information within the application.

### Database Modelling
The database for IE Bank will consist of tables to store relevant user and account data. Below is an outline of the primary entity and its attributes:

### Account Table

- **Description**: Stores user account information.
- **Attributes**:
    - `account_id` (Primary Key): Unique identifier for the account.
    - `user_id` (Foreign Key): Reference to the user associated with the account.
    - `name`: User's name.
    - `balance`: Current account balance.
    - `currency`: User's selected currency (euros or dollars).
    - `country`: User's country.
    - `status`: Account status (active, closed, etc.).
    - `created_at`: Timestamp indicating when the account was created.

### User Table

- **Description**: Stores user details.
- **Attributes**:
    - `user_id` (Primary Key): Unique identifier for the user.
    - `username`: User's username for authentication.
    - `password`: User's hashed password for authentication.
    - `email`: User's email address.
    - `created_at`: Timestamp indicating when the user account was created.

### Relationship

- The `Account` table has a foreign key relationship with the `User` table via the `user_id` attribute.

### Data Access

- Data access and queries will be managed using SQL within the application code, connecting to the specified database management system.

### Data Security

- The database will implement user authentication and authorization to ensure data security.


## Software Quality Assurance(SQA) requirements
### Testing:
The unit tests for the IE Bank application focus on testing individual components or functions in isolation. They verify the correctness of specific code units, helping to catch bugs early and ensure code quality.

The functional tests for the IE Bank application ensure its proper functionality and adherence to requirements. These tests cover a range of scenarios, including account creation, retrieval, and updating, as well as handling non-existent accounts and incorrect routes. They are executed automatically to maintain the application's reliability and performance.
     



