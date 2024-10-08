# Requirements & Design Document

## Introduction
This project involves the continued development of IE Bank Corp's bank account management system. The main goal is to enhance the application by adding a homepage and a new field for account data (Country), ensuring users can test the application in the UAT environment before deployment to production.

## General System Description
The system is a web-based platform for managing bank accounts, allowing users to view, create, and modify account information. The system integrates a frontend built with Vue.js and a backend API developed using Flask and SQLAlchemy, interacting with a SQLite database (locally) and Azure PostgreSQL (in production).

## System Context
The system is part of IE Bank Corp's overall IT architecture and interacts with other banking systems via RESTful APIs. It includes:
- **Frontend**: Vue.js
- **Backend**: Flask, SQLAlchemy
- **Database**: SQLite for local development, Azure PostgreSQL for UAT and production.

## Assumptions
- The development team has access to all required development tools (e.g., Node.js, Python, Git).
- Azure infrastructure is available for UAT and production deployments.
- All stakeholders, including business analysts, will provide timely feedback during UAT.
- The system will scale in future releases to handle additional fields or transactions.

## Constraints
- Compliance with IE Bank Corp's security policies.
- Limited time frame for UAT testing before the production release.
- Only one Azure region can be used for free-tier App Service deployments.
- Budget constraints may limit the scalability options in the first release.

## Software Requirements

### Functional Requirements
- The system must display a homepage with a button to access the accounts page.
- Users must be able to create a new account with an additional "Country" field.
- The system must allow users to view, edit, and delete accounts.
- The application must validate the "Country" field to ensure proper data input.

### Non-functional Requirements

#### Security
- User authentication must be implemented using secure protocols (e.g., OAuth).
- Only authenticated users can access sensitive account data.
- All data must be encrypted in transit and at rest.

#### Availability and Reliability
- The application must be available for testing in UAT from 9 AM to 5 PM.
- The system should have a 99.9% uptime during UAT testing.

#### Recoverability
- In case of failure, the system should recover within 30 minutes with minimal data loss.
- Backups must be conducted every hour during testing.

#### Business Continuity
- In the event of a critical failure, the system must fail over to a secondary server within 1 hour to ensure business continuity.

#### Cost Management
- The system must minimize cloud resource usage to fit within the defined budget for UAT.
- Azure resource costs should be closely monitored to ensure budget limits are adhered to.

#### System Maintenance and Support
- The system must allow for easy updates and patches without downtime.
- Documentation for system maintenance must be provided for future updates.

## Software Modelling

### Use Case and Sequential Model
- **Use Case 1**: Create a bank account with a "Country" field.
  - The user fills out the bank account form with name, country, and other required information, then submits the form.
  - The system validates the data and stores the new account in the database.

### Entity Relationship Diagram (ERD)
- A diagram showing the relationship between accounts, country, and other entities (to be included in future updates).

### Data Flow Diagram (DFD)
- A diagram showing how data flows between the frontend, backend, and database during account creation (to be included in future updates).

## Design

### Infrastructure Architecture Design
- The system will be deployed on Azure, utilizing Azure App Service for the web application and Azure PostgreSQL for database storage.

### GUI Mockups
- The homepage will feature a simple design with a button to access the Accounts page.
- The Accounts page will include a form for entering account details, including the new "Country" field.

### Environments Design
- **Development**: Local environment using SQLite for quick iteration.
- **UAT**: Deployed on Azure using PostgreSQL for database, with the app hosted on Azure App Service.
- **Production**: To be deployed in the same configuration as UAT, with additional scaling features.

### Release Strategy
- The application will be released to UAT first for testing.
- Upon approval in UAT, the system will be released to production after addressing any feedback or bugs.

## Software Quality Assurance (SQA)

### Test Plan
- **Unit Tests**: Write unit tests for each API endpoint, especially for creating an account with the "Country" field.
- **Functional Tests**: Ensure the frontend properly displays and handles the "Country" field in forms.
- **Performance Tests**: Ensure the system can handle 10 simultaneous users during UAT testing.


