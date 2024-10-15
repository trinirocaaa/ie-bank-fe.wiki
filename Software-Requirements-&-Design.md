#Product Description:  
The objective of this project is to enhance the development of IE Bank Corps bank account management system, it is an extension of the existing system. The enhancement is in regards to adding a homepage and a new country field for the account management. The front end is developed through Vue.js, the backend is developed through Flask with a PostreDQL database, and will be deployed through different Azure encrioemtns. 

#Key Features. 
Adding branch protections to all the repositories to prevent pushes to the main branch 
The ability to add a new field for users country information when creating a bank account
Github Flow as the branch-based workflow strategy 
Deployment of a User Acceptance Testing (UAT) environment, thus mimicking a production environment foe when testing before a release
A homepage which includes an index page, thus users navigate to the root URL, which leads to a button with the accounts page 
Bankend API for managing accounts and data integration

#Assumptions  
Platform Availability: The application assumes the availability of an Azure cloud environment to host both the frontend and backend services.
Technology Advancements: The system assumes the stability of technologies like Vue.js, Flask, PostgreSQL, and Azure Bicep.
Personnel: Availability of a development team skilled in frontend (Vue.js) and backend (Flask, Python) technologies.
Hardware: The Azure PostgreSQL server and App Service plan are assumed to be configured and available for the development and UAT environment.

##Constraints  
Standards: The project adheres to Azure App Services and PostgreSQL standards.
Programming Languages: The frontend is built using Vue.js and JavaScript, and the backend uses Python with Flask.
Hardware constraints for the environments include:
Azure PostgreSQL Flexible server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS)
Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)
Development Tools: VS Code is used for local development, and GitHub Actions is used for CI/CD pipelines.
Security: Authentication and secure handling of environment variables in Azure are mandatory.
Risks: Potential delays in deployment to Azure due to CI/CD misconfigurations or resource availability issues.



##System Context  

The IE Bank Account Management System consists of three main components:

Frontend: Built using Vue.js, it provides the user interface for account management, deployed on Azure App Service .

Backend: A Flask-based API handles account data, integration with the PostgreSQL database, and business logic. It is the controller, thus handling the requests made by the user on the front end. This performs an HTTP request, then this is answered by the banned API, which will perform said operation on the database. 

The database serves as the model, storing both the system's data and its structure. It is updated by the backend to ensure the proper execution of operations on the data.


#ARCHITECTURE 

![IMAGE](https://github.com/user-attachments/assets/e552be0b-06a1-46ac-bbb9-ed6dcf2d6095)



##System Environments and Modes  

The code was deployed through two environments. Both use the same database technologies, which would be either local , thus being SQLite, or connected to a development PostreSQL. 

Development: deployed whenever the code is pushed to any branch. This builds the code and runs the tests to validate its functionality. This supports debug mode which allows for troubleshooting an dlvie code reloading (FLASK_DEBUG=1). 

UAT: This is deployed when a pull request is made to merge the main branch. This is the pre-launch testing to ensure that it meets all requirements for a benign launch, thus being used ofr end use testing.

The deployment of both enrioments is automated through Github Actions. 





##Functional Requirements. 

#Home Page
The home page should provide links to all other pages for easy navigation.

#Create Account
Users can access the web app and click on the "Create Account" button to begin the process.
The following details are required to create an account:
a) Name
b) Currency
c) Country (newly added)


#Retrieve All Accounts
The frontend can display a list of all accounts.
The list should include details like account number, status, country, and other relevant information.
Retrieve Account by ID:
Users can view specific account details using the account number.


#Check Currency Support:
Users can see which currencies each account supports (e.g., Euro, USD).

#Account Balance Inquiry:
Users can view the current balance of any account.

#Check Account Status:
Users can see the current status (active/inactive) of an account.

#Change Account Name:
Users can update the name associated with an existing account.

#Delete Account:
Users can delete an account using its unique ID.

#Real-time Updates:
Newly created accounts should instantly appear on the webpage.
Any account modifications should reflect on the webpage in real time.


#API Responses:
When a GET request is made to the API (e.g., through Postman), it should return a JSON file with a list of all accounts and their details.

#Data Storage and Retrieval:
The database should be capable of storing all account details and enabling easy retrieval when needed.

#Unit Testing for Backend:
Individual backend functions should be tested using pytest.

#Functional Testing for Backend:
The API routes should be verified with pytest to ensure proper functionality.


#Backend Testing Before Deployment:
The backend should undergo automated tests each time it is built. Deployment should not proceed if any tests fail.

#Frontend Testing Before Deployment:
The frontend should also be automatically tested to ensure successful builds. If errors are found, the deployment should be halted.

#Automated Resource Provisioning in Azure:
Resources should be provisioned automatically using infrastructure as code (IaC) files from the infrastructure repository during deployment.

#Automatic Deployment to Development Environment:
The development environment should be deployed automatically whenever code is pushed to any branch.

#Automatic Deployment to UAT Environment:
The UAT environment should be deployed automatically when a pull request is made to merge into the main branch.

#Main Branch Protection:
The main branch should have a protection rule that requires a pull request for any merge into the main branch


##Non-Functional Requirements. 

#Security
HTTPS Enforcement: 
Use SSL certificates with Azure App Service to secure all communications and disable HTTP.

#Database Security: 
Restrict access to the Azure Database for PostgreSQL using firewall rules and integrate with Azure Active Directory for user authentication.

#Secure Data Storage: 
Manage sensitive data using Azure Environment Variables for database connection strings and API keys.

#Built-in Security Features: 
Enable Web Application Firewall (WAF) and Azure AD authentication for added protection against vulnerabilities.

##Availability and Reliability

#Continuous Monitoring: 
Implement Azure Application Insights for monitoring and Azure Monitor alerts for issue detection.

#Redundancy and Replication:
Use read replicas for PostgreSQL to ensure performance and minimize failures.

#Blue-Green Deployments: 
Utilize deployment slots for minimizing downtime during updates.

#Load Testing: 
Regularly conduct load testing using Azure Load Testing service.

#Optimization: 
Follow Azure Advisor recommendations to enhance performance and reliability.

##Recoverability
#Point-in-Time Restore: 
Enable for Azure Database to recover from data loss or corruption.

#GitHub Actions for Automation: 
Use scripts to automate deployment and recovery tasks, ensuring minimal manual intervention.


##Software Quality Assurance (SQA) Strategy
#Test Plan and Methodology
The quality assurance process for the IE Bank Account Management System is designed to ensure high standards through multiple testing layers:
Unit Testing: Using pytest, we thoroughly test individual components of the system, such as the Account model, in isolation to ensure they function as expected.

#Functional Testing:
 Automated tests are implemented to confirm that the API endpoints work correctly and respond with the right outputs.

#Integration Testing:
 This step focuses on verifying that various parts of the system, like the API and database, interact smoothly.
#User Acceptance Testing (UAT): 
This phase involves real users testing the system in a near-production environment, evaluating the system’s usability and overall functionality.

##Key Testing Activities
#The main activities within our testing process include:
- Creating and updating automated test suites
- Running continuous integration tests with every code commit
- Conducting regular manual testing sessions

##Testing Tools
To support the testing process, we utilize the following tools:
- pytest for unit and functional tests
- GitHub Actions to automate continuous integration and test execution
- Bruno for API testing and documentation

##Test Categories

#Unit Tests:
Example: test_create_account checks that new accounts are created correctly using the Account model.
#Functional Tests:
Basic endpoint tests like root (/) and '/skull'.
CRUD operations on accounts (GET, POST, PUT, DELETE).
Error handling for various scenarios (e.g., 404 and 500 responses).

##Test Descriptions
Detailed breakdowns of key tests include:
- Functional Testing: This includes a set of automated tests aimed at verifying critical functions:
- Basic Endpoint Tests: These ensure that endpoints like root (/) and '/skull' respond with expected status codes.

#Account Management Tests:
GET /accounts: Verifies a successful response with a 200 status code.
POST /accounts: Checks that creating an account with valid data returns the correct status and details.
GET /accounts/:id: Ensures correct retrieval of specific account details.
PUT /accounts/:id: Tests updating account information.
DELETE /accounts/:id: Confirms that accounts can be deleted and no longer appear in the list.

- Unit Testing: Focused on validating individual components, particularly the Account model:
The test_create_account function ensures proper initialization of fields like name, currency, and country.
Confirms that an account_number is generated and the initial balance is set to zero.
Checks that new accounts default to an "Active" status.

- User Acceptance Testing (UAT): This phase allows real users to interact with the application in a controlled environment that closely resembles production. Users perform tasks such as account creation and transactions, providing feedback on usability and functionality. Any issues or unmet expectations are documented and addressed before deployment, ensuring the product meets user needs and enhances satisfaction.


