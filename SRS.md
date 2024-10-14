# Dvops HW1 SRS

## 1. Introduction

### 1.1 Product Description

The IE Bank System is a modern, web-based banking solution designed to provide customers with a seamless and secure experience for managing their finances. The platform allows users to open bank accounts, view transaction histories, transfer money, and perform financial transactions in real time. It is scalable, cloud-hosted, and ensures data security through compliance with the latest industry standards.

Key features include:

- **Account Management**: Users can create, update, and delete accounts.
- **Transaction Processing**: Secure, real-time transaction handling between accounts.
- **API Integrations**: Integration with third-party financial services for external payments.
- **Scalability**: Built to scale in a cloud environment using Azure services.

The goal of this project is to provide users with a modern digital banking experience that is secure, fast, and scalable, meeting the needs of both individual users and small businesses.

## 2. Assumptions and Constraints

### 2.1 Assumptions

- The platform will be deployed on Azure using services like Azure App Service and Azure PostgreSQL.
- The system will handle up to 10,000 concurrent users initially, with potential for scaling.
- Third-party APIs for handling transactions and user authentication will remain stable and reliable.
- The project team is skilled in Vue.js (frontend), Node.js (backend), and Azure services for cloud deployment.

### 2.2 Constraints

- The platform must comply with PCI-DSS security standards to protect user data and ensure secure transactions.
- A strict project deadline of 6 months.
- The technology stack must include Vue.js for the frontend and Node.js for the backend, with PostgreSQL as the database solution.
- Budget constraints for both initial development and ongoing cloud infrastructure costs.
- Potential external risks, such as cyberattacks and API downtimes, must be managed.

## 3. General System Description

### 3.1 System Context

The IE Bank system consists of the following components:

- **Frontend (Vue.js)**: A responsive user interface that allows users to interact with their accounts and view transaction details.
- **Backend (Node.js)**: Handles the business logic, processes API requests, and interacts with the database.
- **Database (PostgreSQL)**: Stores user details, account information, and transaction history.

### 3.2 System Environments

- **Development Environment**: Local setup for developers, utilizing Docker containers to manage dependencies.
- **Cloud Environment**: Deployed on Azure App Services for scalability and performance.
- **User Acceptance Testing (UAT)**: Simulated production environment used to test before full deployment.

## 4. Infrastructure Architecture Design
<img width="1161" alt="Screenshot 2024-10-14 at 19 24 14" src="https://github.com/user-attachments/assets/3e79eca0-301d-4a9e-94ac-eaea727f4ff1">

The system is hosted entirely on Azure, with the following components:

- **Azure App Service**: Hosts the frontend (Vue.js) and backend (Node.js) applications.
- **Azure PostgreSQL**: Serves as the database for storing user and transaction data.
- **Azure DevOps**: Used for continuous integration and deployment.

## 5. Release Strategy

The release strategy will follow a blue-green deployment model, ensuring no downtime during deployment. Staging environments will be used to test new releases before switching the live environment to the updated version.

## 6. Functional Requirements

1. **Users can create, update, and delete bank accounts**:  
   Users should be able to create new accounts, update account information, and delete accounts as needed. The process must be secure and validate user inputs to prevent errors or fraudulent activities.

2. **Secure login using multi-factor authentication**:  
   Users will authenticate with a username, password, and an additional authentication factor, such as an OTP (one-time password) sent via SMS or email, ensuring a high level of security.

3. **Users can view account balances in real time**:  
   Users should be able to see their current account balances updated in real time, reflecting all transactions without delays.

4. **Users can view transaction history**:  
   The system will allow users to access a detailed history of all their transactions, including timestamps, amounts, and transaction types, for any of their accounts.

5. **Users can initiate and complete transfers between accounts**:  
   Users should be able to transfer funds between their accounts within the bank or to other banks, ensuring a smooth and intuitive transfer process.

6. **Admins can manage user accounts and permissions**:  
   Admin users should have the capability to manage all aspects of user accounts, including resetting passwords, updating user details, and assigning roles or permissions.

7. **The system provides real-time notifications for all transactions**:  
   Users will receive instant notifications via email or SMS for every transaction conducted, enhancing security and user experience.

8. **Users can set up and manage account alerts**:  
   Users can configure custom alerts, such as balance thresholds or transaction limits, to receive notifications when certain conditions are met.

9. **The system supports multiple currencies and displays real-time currency exchange rates**:  
   Users can open accounts in different currencies, and the system will provide up-to-date exchange rates to assist with transactions involving currency conversion.

10. **Users can export transaction history to a PDF**:  
    Users should be able to export their transaction history in a user-friendly PDF format for record-keeping or accounting purposes.

11. **The system integrates with third-party payment processors**:  
    The system will integrate with third-party payment APIs to facilitate external payments, such as paying bills or transferring money to accounts in other financial institutions.

12. **Password recovery options for users**:  
    Users should have multiple options for recovering their passwords, such as answering security questions or receiving password reset links via email.

13. **Users can update personal information (address, phone number, etc.)**:  
    Users will be able to update their personal details directly from their profile settings, ensuring that the bank has up-to-date contact information.

14. **The system supports mobile devices and responsive design**:  
    The platform will be optimized for use on mobile devices and support responsive design to provide a good user experience across various screen sizes.

15. **Secure data encryption for all stored information**:  
    Data at rest and data in transit will be encrypted using modern encryption standards like AES-256 to ensure user information is protected from unauthorized access.

16. **The system supports API access for third-party applications**:  
    Secure APIs will be available for third-party applications to connect and interact with user accounts, providing opportunities for additional features and integrations.

17. **Users can create, view, and manage financial reports**:  
    Users will be able to generate custom financial reports based on their transactions, helping them track spending, manage budgets, and monitor account activity.

18. **Error handling and notifications for failed transactions**:  
    The system will notify users of any issues during transactions, providing appropriate error messages and logging the events for further investigation.

19. **Users can set spending limits on their accounts**:  
    Users will have the option to set daily or monthly spending limits on their accounts to help manage their finances and prevent excessive spending.

20. **Admins can monitor system health and generate performance reports**:  
    Admins will have access to tools for monitoring the system's performance, including metrics like response times and server loads, and generating reports to assess system health.


## 7. Non-Functional Requirements

### 7.1 Security

1. Data encryption both at rest and in transit using AES-256.
2. Role-based access control (RBAC) to restrict user permissions.
3. Regular penetration testing to ensure system security.
4. Detailed audit logs for all user activity.
5. Multi-factor authentication required for all user accounts.

### 7.2 Availability and Reliability

1. The system will maintain a 99.9% uptime, with scheduled maintenance periods during low-traffic hours.
2. Real-time monitoring to detect and resolve issues proactively.
3. Failover mechanisms in place to recover from unexpected outages.
4. Automated database backups taken daily.
5. High availability with load balancing to distribute traffic evenly.

### 7.3 Recoverability

1. The system must recover from major incidents within 15 minutes.
2. Full backups taken every 24 hours, with transaction logs stored in real-time.
3. Disaster recovery plan includes failover to a secondary Azure region.
4. Regular disaster recovery drills to test system resilience.
5. Detailed post-incident analysis conducted for every failure.

### 7.4 Business Continuity

1. The system must continue providing essential banking services even during partial outages.
2. High-availability architecture to avoid any single points of failure.
3. The system supports rapid scaling to accommodate sudden traffic surges.
4. Regular updates on system status and issues provided to users.
5. Cloud infrastructure ensures that essential services remain operational even during major incidents.

### 7.5 Cost Management

1. The cloud infrastructure must not exceed $50,000 in monthly costs.
2. Unused virtual machines and databases must be decommissioned automatically.
3. Autoscaling enabled to meet demand while reducing idle resource usage.
4. Cloud resource costs are reviewed and optimized quarterly.
5. Reserved instances used to reduce costs for predictable workloads.

## 8. Software Modelling

### 8.1 Use Case: Register User

- **Summary**: Users must register an account with personal information.
- **Steps**:
    1. Users submit their name, email, and password.
    2. System verifies the information and stores it in the database.
    3. Confirmation email is sent to the user.

### 8.2 Use Case: Transaction Processing

- **Summary**: Users can transfer money between accounts.
- **Steps**:
    1. User selects the source and destination accounts.
    2. User enters the amount to be transferred.
    3. System processes the transaction and updates both account balances.

### 8.3 Use Case: View Transaction History

- **Summary**: Users can view their complete transaction history.
- **Steps**:
    1. User selects an account.
    2. System retrieves and displays the transactions from the database.

## 9. Software Quality Assurance (SQA) Requirements

### 9.1 Quality Plan

- **Change Control**: All changes must be reviewed and approved by the project manager before deployment.
- **Configuration Management**: GitHub is used for version control, ensuring that every change is tracked.
- **Release Control**: Each release is tested in a staging environment before production deployment.

### 9.2 Test Plan

- **Testing Approach**: Unit, integration, and performance tests will be conducted for each feature.
- **Tests to be Performed**:
    1. Functional testing for account management and transactions.
    2. Security testing for encryption and multi-factor authentication.
    3. Load testing to ensure system scalability.



