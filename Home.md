Software Requirements Specification Document
# IE Bank - Simplifying Banking
## Introduction
**Purpose**
- IE Bank is a user-friendly banking application designed to simplify the account creation and management process, catering to a global audience.

**Features and Capabilities**

**Easy Account Setup**
- Users can swiftly create bank accounts by providing their name and selecting their preferred currency (euros or dollars) and country.

**Currency and Country Flexibility**
- IE Bank offers currency choice to accommodate users from different regions.

**Account Deletion**
- Users have the option to easily delete their accounts, enhancing transparency and user control.

**Account Editing**
- Users can easily edit the name of the account at any point in time.

## Objectives
**Accessibility**
- Make banking services accessible to a wide demographic, including newcomers to banking.

**Efficiency**
- Streamline account creation for a hassle-free experience.

**Choice**
- Allow users to select their preferred currency and country.

**Transparency**
- Enable account deletion for user empowerment.

## Constraints
### Backend
**Standards Used:**
- RESTful API design standards for creating web services.
- Best practices for Python code style and readability.
- Conventional API endpoint naming and HTTP status code usage.

**Preferred Software Programming Languages:**
- Python 3.11.5

**Required Development Tools:**
- Flask 2.2.2 for building the backend web application.
- Flask-Cors 3.0.10 for handling Cross-Origin Resource Sharing.
- Flask-SQLAlchemy 2.5.1 for database integration.
- psycopg2 2.9.7 for PostgreSQL database connectivity.
- python-dotenv 0.21.0 for managing environment variables.
- SQLAlchemy 1.4.41 for SQL query building.
- SQLite 3.43.0 for development and testing databases.

### Frontend
**Standards Used:**
- JavaScript and TypeScript best practices.
- Web application design principles.
- Usage of common frontend frameworks and libraries.

**Preferred Software Programming Languages:**
- Node v18.17.1

**Required Development Tools:**
- Node.js for JavaScript runtime.
- npm 9.6.7 for managing frontend packages and dependencies.

### Infrastructure
**Standards Used:**
- Infrastructure as Code (IAC) best practices for deploying resources in a cloud environment.
- Azure Resource Manager (ARM) template standards for creating and managing Azure resources.
- Azure CLI command-line standards for interacting with Azure services.

**Preferred Software Programming Languages:**
- None, as infrastructure is managed using Azure CLI and ARM templates.

**Required Development Tools:**
- Azure CLI 2.51.0 for managing Azure resources and deploying infrastructure components.

## General System Description
### System
IE Bank caters to a diverse set of users to ensure a seamless and compliant banking experience. IE Bank enables quick account creation, currency choice (euros or dollars), and easy account deletion, providing users with a seamless and flexible banking experience.
Stakeholders in the IE Bank project include users seeking efficient banking services, administrators responsible for system maintenance, regulatory authorities overseeing compliance, and developers dedicated to software development and maintenance.

### System Architecture Design
#### Introduction
The system architecture design outlines the structure and components of our cloud-based application. We leverage Azure services for hosting and deployment, ensuring scalability, reliability, and security.
#### Architecture Overview
Our system is composed of three primary components:
1. **Frontend Application**:
   - Written in JavaScript, the frontend leverages Vue.js for dynamic user interfaces.
   - Deployed to Azure App Service (Dev and UAT).
   - Consumes the backend API for data retrieval and interaction.
2. **Backend Application**:
   - Developed in Python, powered by Flask.
   - Azure App Service hosts the backend (Dev and UAT).
   - Connects to Azure PostgreSQL for data storage.
3. **Infrastructure**:
   - Azure Resource Manager templates (Bicep) define the infrastructure.
   - Deploys Azure resources, such as Azure App Service, Azure PostgreSQL, and Application Insights.
   - Manages development and UAT environments.
#### Key Components
1. **Frontend Application**:
- Vue.js: The frontend framework for building user interfaces.
- Azure App Service: Hosts the frontend application, using the free tier for development and a basic tier for UAT.
- Continuous Integration/Continuous Deployment (CI/CD): GitHub Actions automate deployment to Azure App Service.
- API Interaction: The frontend communicates with the backend API for data retrieval and interaction.

2. **Backend Application**:
- Python 3.11.5: The programming language for the backend.
- Flask 2.2.2: Powers the RESTful API endpoints.
- Azure App Service: Hosts the backend API on the free tier for development and a basic tier for UAT.
- Azure PostgreSQL: Stores and manages data with Flask-SQLAlchemy.
- Environment Variables: Secrets and configuration parameters stored securely in GitHub Secrets and used for database connections.

3. **Infrastructure**:
- Azure Resource Manager (ARM) Templates (Bicep): Define and deploy infrastructure.
- Azure Resources: Provisioned resources, including Azure App Service, Azure PostgreSQL, and Application Insights.
- GitHub Secrets: Safely manage sensitive data and authentication credentials.
- Azure Application Insights: Provides application monitoring, helping to identify and diagnose issues.
#### Deployment
- Azure hosts the development and UAT environments, ensuring scalability and reliability.
- GitHub Actions automate the deployment process.
- Development and UAT environments are isolated, each with its Azure App Service and Azure PostgreSQL instances.
#### Security
- GitHub Secrets are securely managed to prevent unauthorized access to confidential data.
- Azure services are secured and configured according to best practices.
- Application Insights helps monitor and identify security issues in real-time.
#### Scalability
- Azure App Service supports scaling as per demand.
- Azure PostgreSQL offers scalability options.
- The system architecture is designed to handle increased workloads efficiently.
#### Availability and Reliability
- Azure ensures high availability and reliability for our application.
- Deployment to separate development and UAT environments minimizes interference between the two.
#### Maintenance and Monitoring
- GitHub Actions streamline application updates and deployments.
- Azure Application Insights provides monitoring for application performance and errors for both the development and UAT environments.
- Regular maintenance activities ensure the smooth operation of the system.
#### Conclusion
Our system architecture design leverages Azure cloud services to create a robust, secure, and scalable application. It is designed to meet the development and UAT requirements while ensuring efficient deployment, maintenance, and monitoring.

### Release Strategy and Environments Design
#### Version Control
The project maintains a robust version control strategy using Git and is hosted on GitHub. This strategy encompasses the following key elements:
- **Git**: Git is the cornerstone of our version control system, allowing for the systematic tracking of code changes and their evolution over time.
- **GitHub**: The project repository is hosted on GitHub, providing a collaborative and web-based platform for effective version control.
- **Branching Strategy**: The project utilizes Git branching to develop new functionalities and enhancements. Changes are isolated within branches and then merged into the main codebase.
#### Environments
The project leverages various environments for development, testing, and user testing, ensuring a well-structured workflow for enhancing the existing codebase.
- **Local Development Environment**: Individual developers have their local machines as primary development environments. Here, code can be rapidly written, tested, and debugged.
- **Development Environment**: Azure serves as the host for the Development Environment, which plays a pivotal role in integrating and testing code enhancements. The Development Environment features include:
  1. **The Development Workflow**: The project features configured workflows that automate code deployment to the Development Environment. These workflows are designed to trigger on each code commit to branches other than 'main,' ensuring that code changes are systematically deployed and tested.
- **User Acceptance Testing (UAT) Environment**: The UAT Environment is crucial for quality assurance and acceptance testing. In this environment, a unique approach is implemented:
  1. **Pull Request-Based Trigger**: To maintain the integrity of the main codebase, workflows for the frontend and backend repositories are automatically triggered when a pull request is created to the 'main' branch. This workflow design ensures thorough testing and validation of enhancements in the UAT Environment before code is merged into the main branch.
- **Infrastructure Workflow**: A dedicated workflow focuses on deploying the required cloud resources and services for the Development and UAT Environments. This workflow guarantees that the infrastructure components are provisioned accurately to support the code deployments.
 
## Functional Requirements
### User Account Creation
- **Description:** The system must allow users to create accounts by providing their name, selecting their preferred currency (euros or dollars), and country. This functionality is vital to enable new users to join IE Bank's ecosystem and enjoy its services.
- **Preconditions:** The user is not logged in.
- **Postconditions:** Upon successful account creation, the user possesses a new bank account with the specified details.
### Currency Selection
- **Description:** Users should have the option to choose between euros and dollars as their primary currency during the account creation process. This flexibility in currency selection caters to the diverse financial preferences of users from different regions.
- **Preconditions:** The user is in the account creation process.
- **Postconditions:** The user's selected currency is saved and associated with their account.
### Country Selection
- **Description:** Users should be able to choose the country they're from. This feature facilitates personalization and ensures that user accounts accurately reflect their geographic location, which can be essential for various banking services.
- **Preconditions:** The user is in the account creation process.
- **Postconditions:** The user's selected country is saved and linked to their account.
### Account Deletion
- **Description:** The software must enable users to easily delete their accounts, ensuring a user-friendly process. This feature empowers users to maintain control over their accounts and privacy, allowing them to exit the platform when desired.
- **Preconditions:** The user is in the accounts page.
- **Postconditions:** Initiating the account deletion process marks the user's account for deletion, which can subsequently be confirmed or reversed.

These functional requirements capture the essential functionalities of the IE Bank application related to account creation, currency and country selection, and account deletion. They are crucial in ensuring a seamless and user-friendly experience for IE Bank users.

## Interface Requirements
### User-Friendly Account Creation
- Intuitive interface for quick and hassle-free account setup, including name input, currency selection (euros or dollars), and country input.
### Editing the Account
- Users should be able to edit the name of the account at any point.
### Account Deletion
- A straightforward interface for users to easily delete their accounts when needed.
### Cross-Platform Compatibility
- Ensure IE Bank is accessible and functions seamlessly on various devices and platforms.

## Non-functional Requirements
### Systemic Maintenance and Support

Scalability
1. Cloud Deployment: The application is hosted on the Azure cloud platform to ensure scalability and availability.
2. Azure Services Configuration: Specific Azure services are employed in the deployment strategy, with distinct configurations for different environments:
   - Development Environment:
     - App Service Free Tier: The Development Environment utilizes the Azure App Service Free tier to support the application. This choice aligns with cost-effectiveness for the development phase while providing necessary scalability.
   - User Acceptance Testing (UAT) Environment:
     - Azure App Service Basic Tier: The UAT Environment operates on the Azure App Service Basic tier, designed to meet the performance requirements during testing and validation stages.

Reliability
1. Service Availability: The application leverages Azure's service-level agreements (SLAs) to guarantee high availability and minimize downtime.
2. Backup and Recovery: Regular backups of application data and configurations are maintained to ensure rapid recovery in the event of data loss or service interruptions.

Security, Configuration Management, and Compliance
1. **GitHub Secrets:** Sensitive information, such as API keys, access tokens, and other confidential data, is securely stored in GitHub secrets. These secrets are used to maintain secure connections between the application and external services, as well as to manage access to cloud resources and databases.
2. **Azure Security Practices:** The application's cloud deployment adheres to Azure's robust security practices, ensuring data protection, access control, and compliance with industry standards.
3. **Data Encryption:** Sensitive data stored in Azure PostgreSQL databases is encrypted to maintain data integrity and confidentiality.

Systemic Maintenance and Support
1. **User Support and Training:** Users are provided with assistance and support. For instance, in cases where users forget to fill out all required fields in order to create an account, an error notification allows them to know what they need to fill out in order to have a smooth experience. 
2. **Monitoring and Alerts:** Continuous monitoring of the system's performance, availability, and security is established. Alerts are configured to notify administrators of potential issues.
3. **Version Control and Change Management:** Effective version control and change management processes are implemented, ensuring that code versions and changes are managed systematically.
4. **Documentation:** Up-to-date documentation is maintained, covering system architecture, configurations, and operational processes.
5. **Service Level Agreements (SLAs) with cloud services:** Service Level Agreements are established to outline expected levels of service, including response times for issue resolution.

The comprehensive set of non-functional requirements ensures that the application is not only scalable and reliable but also well-supported in terms of maintenance and user support. 

## Software Modeling
### Use Case and Sequential Model
#### Use Case Model
The Use Case Model outlines the various interactions between users and the IE Bank application. It illustrates the functional requirements of the system in terms of user actions and system responses. Below are some key use cases:
- **Use Case 1: User Account Creation**
  - **Actor**: User
  - **Description**: Allows users to create a new bank account.
  - **Preconditions**: User is not logged in.
  - **Postconditions**: User has a new bank account.
  Sub use cases for the first use case are:
  - **Sub Use Case 1: Currency Selection**
    - **Actor**: User
    - **Description**: Enables users to select their preferred currency during the account creation process.
    - **Preconditions**: User is in the account creation process.
    - **Postconditions**: User's selected currency is saved.
  - **Sub Use Case 2: Country Selection**
    - **Actor**: User
    - **Description**: Allows users to choose their country during account creation.
    - **Preconditions**: User is in the account creation process.
    - **Postconditions**: User's selected country is saved.
- **Use Case 4: Account Deletion**
  - **Actor**: User
  - **Description**: Permits users to initiate the account deletion process.
  - **Preconditions**: User is logged in.
  - **Postconditions**: User's account is marked for deletion.
- **Use Case 5: Editing Account Information**
  - **Actor**: User
  - **Description**: Enables users to edit their account name.
  - **Preconditions**: User is logged in.
  - **Postconditions**: User's account information is updated.
#### Sequential Model
- **Sequential Model for User Account Creation**
1. User navigates to the IE Bank website.
2. User clicks on the "Create Account" button.
3. The system presents a registration form with fields for the user's name, currency selection, and country selection.
4. User enters their name, selects their preferred currency (euros or dollars), and chooses their country.
5. User submits the registration form.
6. The system validates the provided information and creates a new user account.
7. The system sends a confirmation message to the user.
8. User receives a notification that their account is successfully created.
- **Sequential Model for Account Deletion**
1. User logs in to the IE Bank website.
2. User navigates to their account.
3. User selects the option to delete their account.
4. The system marks the user's account for deletion.
5. The system sends a confirmation message to the user.
6. User receives a notification that their account is marked for deletion.
- **Sequential Model for Editing Account Information (Name)**
1. User logs in to the IE Bank website.
2. User navigates to their account.
3. User selects the option to edit their account information.
4. The system presents a form with a field for changing the account name.
5. User enters the new account name.
6. User submits the form.
7. The system validates the provided information and updates the account name.
8. The system sends a confirmation message to the user.
9. User receives a notification that their account information has been updated.

### Class Model
The software system employs an Object-Relational Mapping (ORM) approach, utilizing the SQLAlchemy library in Python. One of the key entities within the system is the 'Account' class.
#### Account Class Attributes:
The 'Account' class is central to the system's functionality, representing user accounts and financial data. It includes the following attributes:
- **name:** User-provided name.
- **account_number:** System-generated account number.
- **balance:** Default balance (initially 0).
- **currency:** User-selectable currency.
- **country:** User-selectable country.
- **status:** Account status managed by the system.
- **created_at:** Date and time of account creation.
These attributes play a crucial role in managing and tracking user account information within the application.
#### Methods
- `get_accounts()`: Retrieves a list of all accounts 
- `get_account(id)`: Retrieves a specific account by ID.
- `update_account(id)`: Updates user's name.
- `delete_account(id)`: Deletes a specfic account by ID.
This class model represents the core entity for managing user account information within the application.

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

## Software Quality Assurance(SQA) requirements
### Test Plan
In the process of developing and deploying the IE Bank application, a comprehensive set of tests has been designed to ensure its functionality, reliability, and security. The test plan is divided into two key categories: Unit Tests and Functional Tests.
#### Unit Tests
**Create Account :**
The primary objective of this unit test is to verify the correct creation of an account in the IE Bank application. It evaluates the following aspects:
- Name, Currency, and Country: Ensures that user-provided data for the account creation process is correctly saved in the system.
- Account Number: Verifies the generation of a unique account number.
- Balance: Confirms that the default account balance is set to 0.0.
- Status: Validates that the account is initially set as "Active."
#### Functional Tests
**Get Accounts :**
This functional test is designed to validate the functionality of retrieving accounts from the IE Bank application. It evaluates the following:
- Flask Application: Checks that the Flask application is capable of serving the '/accounts' page.
- Response: Ensures that the response returned by the application is valid and successful (HTTP status code 200).

**Dummy Wrong Path :**
The Dummy Wrong Path test examines the IE Bank application's response to a non-existent page request ('/wrong_path'). It verifies the following:
- Flask Application: Evaluates the Flask application's handling of invalid paths.
- Response: Confirms that the application responds with an HTTP status code 404 (Not Found).

**Create Account :**
This test focuses on the functionality of creating new user accounts in the IE Bank application. It evaluates the following:
- Flask Application: Validates that the application correctly processes account creation requests.
- Response: Ensures that the response to the account creation request is valid and successful (HTTP status code 200).

**Get Account :**
The Get Account functional test checks the application's ability to retrieve a specific account page. It examines the following:
- Flask Application: Confirms that the Flask application can successfully serve a single account page.
- Response: Ensures that the response returned by the application is valid and successful (HTTP status code 200).

**Update Account :**
This functional test is designed to verify the application's ability to update account information. It evaluates the following:
- Flask Application: Validates that the application correctly processes account update requests.
- Response: Ensures that the response to the account update request is valid and successful (HTTP status code 200).

**Delete Account :**
The Delete Account functional test examines the application's handling of account deletion requests. It evaluates the following:
- Flask Application: Validates that the application correctly processes account deletion requests.
- Response: Ensures that the response to the account deletion request is valid and successful (HTTP status code 200).

These tests collectively aim to validate the core functionalities of the IE Bank application, ensuring that it operates efficiently, provides a seamless user experience, and maintains data integrity and security.

     



