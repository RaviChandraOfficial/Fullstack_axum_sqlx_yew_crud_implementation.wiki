# Welcome to the "Fullstack_axum_sqlx_yew_crud_implementation" in Rust!

## Project Overview
This project is a full-stack Rust application that leverages various technologies to provide a comprehensive solution for CRUD operations. The backend is powered by Axum, using PostgreSQL for data management, and AWS Cognito for secure user authentication. The frontend is built using Yew, HTML, and CSS, offering a graphical user interface to interact with the backend services.
## Technologies Used
### Backend: Axum
### Database: PostgreSQL
### Authentication: AWS Cognito
### Frontend: Yew, HTML, CSS

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Backend](#backend)
- [CRUD Implementation](#crud-implementation)
- [Middleware](#middleware)
- [Database](#database)
- [Cloud Service](#cloud-service)
- [Frontend](#frontend)

## Installation
#### Prerequisites
#### Rust
#### PostgreSQL
#### AWS Account

## Steps
#### Clone the repository.
#### Install Rust if not already installed.
#### Run cargo build to install dependencies.
#### Create a .env file with AWS Cognito and PostgreSQL configurations.
#### Install Trunk using cargo install trunk.
#### Run the backend with cargo run and the frontend with trunk serve.

## Backend Details
 The backend uses Axum to facilitate CRUD operations and manage the application logic.

## CRUD Implementation
Endpoints are defined to handle Create, Read, Update, and Delete operations for various resources, utilizing PostgreSQL for data persistence.

## Middleware Integration
Middleware in Axum handles authentication with AWS Cognito and other necessary cross-cutting concerns to ensure security and data integrity.

## Database Configuration
Ensure PostgreSQL is properly installed and configured as per the details in your .env file.

## Cloud Services
User authentication is managed through AWS Cognito. Set up a user pool and an app client, updating the .env file with the relevant AWS credentials.

## Frontend Architecture
The frontend is developed with Yew, which communicates with the backend to perform CRUD operations and provides a responsive user experience.

## Additional Useful Information regarding CRUD Implementation
### Create (POST):
1. Endpoint: /api/resource/create
2. Functionality: Receives JSON data representing a new resource item. Validates the data using predefined schemas and inserts it into the corresponding PostgreSQL table.
3. Response: Returns the ID of the newly created item and a success message or an error message detailing why creation failed.

## Read (GET):
* Endpoint: /api/resource
* Functionality: Fetches and returns a list of all resource items from the PostgreSQL database. Additional query parameters can be used to filter the results based on specific criteria (e.g., date range, user ID).
* Response: Returns a JSON list of resource items or an error message if the items cannot be retrieved.
* Endpoint: /api/resource/{id}
* Functionality: Fetches a single resource item by its ID from the PostgreSQL database.
* Response: Returns a JSON object of the resource item or an error message if the item cannot be found.

## Update (PUT):
* Endpoint: /api/resource/{id}/update
* Functionality: Receives JSON data with updates for an existing resource item identified by ID. Validates the changes against the resource schema and applies them to the corresponding item in the PostgreSQL database.
* Response: Returns a success message confirming the update or an error message detailing why the update failed.

## Delete (DELETE)
* Endpoint: /api/resource/{id}/delete
* Functionality: Deletes a resource item identified by ID from the PostgreSQL database.
* Response: Returns a success message confirming the deletion or an error message if the deletion fails.

## Error Handling
* All CRUD operations include error handling that captures common issues such as database connection errors, validation failures, and unexpected server errors.
* Errors are returned as HTTP responses with appropriate status codes and descriptive error messages to help clients diagnose issues.


## Security Considerations
* CRUD operations are protected by middleware that checks for valid authentication tokens obtained via AWS Cognito.
* Sensitive data is sanitized and validated to prevent SQL injection and other common security vulnerabilities.



This enhanced documentation provides a clearer view of how CRUD operations are implemented and managed in your project, which is vital for developers working on the application or for those interested in understanding its backend architecture.


