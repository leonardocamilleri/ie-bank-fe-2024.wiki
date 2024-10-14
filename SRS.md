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

- **Data Encryption**:  
  All data must be encrypted at rest and in transit using AES-256 encryption. This ensures data privacy, even if it is intercepted or accessed improperly.

- **Role-Based Access Control (RBAC)**:  
  RBAC is implemented to ensure that only authorized users can access specific features and data. User permissions are assigned based on their role within the organization, preventing unauthorized actions.

- **Regular Penetration Testing**:  
  The system will undergo regular penetration tests performed by both internal and third-party security teams. These tests aim to identify vulnerabilities before they can be exploited by attackers.

- **Audit Logs**:  
  Detailed audit logs will record all user actions, including access and modifications to sensitive data. These logs will be securely stored and regularly reviewed for suspicious activity, ensuring accountability.

- **Multi-Factor Authentication (MFA)**:  
  All user accounts must use MFA to verify identity during login. This additional security layer will include using a mobile device or email-based code in addition to a password, greatly enhancing system security.

### 7.2 Availability and Reliability

- **Uptime**:  
  The system will maintain 99.9% uptime, with maintenance periods scheduled during low-traffic hours to minimize user impact. This ensures users have access to banking services almost all the time.

- **Real-Time Monitoring**:  
  Real-time monitoring systems will be deployed to detect anomalies and potential issues, allowing the team to proactively resolve them before they impact users. Tools such as Azure Monitor will be used for monitoring application health.

- **Failover Mechanisms**:  
  Failover mechanisms will be implemented to ensure continuity in case of unexpected outages. This includes automatic switchover to backup services, reducing downtime.

- **Automated Backups**:  
  Automated daily backups of databases will be scheduled to safeguard user data. Backup copies will be securely stored to ensure data availability in case of system failures.

- **Load Balancing**:  
  Load balancers will distribute incoming traffic across multiple servers, ensuring high availability and preventing a single server from becoming a point of failure.

### 7.3 Recoverability

- **Incident Recovery**:  
  The system must recover from major incidents within 15 minutes to ensure minimal service interruption. Automated processes will handle failover and data recovery to achieve this goal.

- **Backups and Transaction Logs**:  
  Full backups will be performed every 24 hours, while transaction logs will be captured in real-time. This allows restoration of data up to the point of failure.

- **Disaster Recovery Plan**:  
  The disaster recovery plan includes failover to a secondary Azure region in case of catastrophic failure. This redundancy ensures the availability of services even if the primary region becomes inaccessible.

- **Disaster Recovery Drills**:  
  Regular drills will be conducted to ensure disaster recovery plans are effective. These tests will simulate real-world failure scenarios to verify that all recovery steps function as expected.

- **Post-Incident Analysis**:  
  After every incident, a detailed post-incident analysis will be performed. The objective is to identify the root cause and make improvements to prevent future occurrences.

### 7.4 Business Continuity

- **Essential Services During Outages**:  
  The system must continue providing essential banking services during partial outages. Non-critical components can be paused, but core banking operations must remain available.

- **High-Availability Architecture**:  
  The system's architecture will feature high-availability design, avoiding any single points of failure. Key infrastructure components will be duplicated to ensure continuity.

- **Scalability for Traffic Surges**:  
  To accommodate sudden spikes in demand, the system supports rapid scaling. This could occur during events such as product launches or promotions.

- **User Updates**:  
  Users will receive regular updates on the system status and issues via email or web notifications. This transparency helps keep users informed during any interruptions.

- **Cloud Infrastructure**:  
  Using cloud infrastructure like Azure ensures that essential services remain operational even in the event of major incidents. Automated failover and load balancing ensure continuity.

### 7.5 Cost Management

- **Monthly Budget Cap**:  
  The cloud infrastructure's cost must not exceed $50,000 per month. This budget cap ensures the project's cost-effectiveness and helps avoid unexpected expenditures.

- **Automatic Decommissioning**:  
  Unused virtual machines and databases will be automatically decommissioned to minimize idle costs. Scheduled jobs will identify and remove unused resources regularly.

- **Autoscaling for Efficiency**:  
  Autoscaling will be implemented to dynamically adjust resources to meet demand. When the system's load reduces, the resources are scaled back to save costs, avoiding paying for underutilized infrastructure.

- **Quarterly Cost Review**:  
  Cloud resource usage and costs will be reviewed and optimized quarterly. Any unnecessary expenditures will be flagged, and new optimization opportunities will be explored.

- **Reserved Instances**:  
  When workloads are predictable, reserved instances will be used to reduce overall costs. Azure reserved instances provide significant discounts compared to on-demand instances for predictable resources.

## 8. Software Modelling

### 8.1 Use Case: Register User

- **Summary**:  
  Users must register an account with personal information to access the bank's digital services.

- **Steps**:
  1. **User Input**:  
     Users submit their name, email, and password using the registration form available on the platform. They must also agree to the terms and conditions.

  2. **Validation**:  
     The system verifies the information provided by checking the format of the email, ensuring the password meets security requirements (minimum length, complexity, etc.), and checking for any existing accounts with the same email address.

  3. **Database Storage**:  
     Upon validation, the system securely stores the user's data, including encrypted passwords, in the user database.

  4. **Email Confirmation**:  
     A confirmation email is sent to the user with an activation link to verify their email address.

  5. **Account Activation**:  
     When the user clicks the activation link, their account status is updated to "Active" in the system, allowing them to access banking services.

  6. **Error Handling**:  
     If the user provides incorrect or incomplete data, the system displays appropriate error messages, prompting the user to correct the data.

### 8.2 Use Case: Transaction Processing

- **Summary**:  
  Users can transfer money between accounts within the bank or to external accounts.

- **Steps**:
  1. **Account Selection**:  
     The user selects the source account from which they wish to transfer funds and the destination account, which could be either within the bank or an external account.

  2. **Input Transfer Details**:  
     The user enters the amount to be transferred, and optionally adds notes or a reference to the transaction.

  3. **Validation**:  
     The system checks if the source account has sufficient balance, validates the transfer amount, and confirms that the destination account details are correct.

  4. **Confirmation**:  
     A summary of the transfer, including the source, destination, and amount, is shown to the user for confirmation. The user must confirm the transaction before proceeding.

  5. **Processing Transaction**:  
     Upon confirmation, the system processes the transaction by debiting the amount from the source account and crediting it to the destination account.

  6. **Notification**:  
     A notification (via email or SMS) is sent to the user indicating the success or failure of the transaction.

  7. **Audit Logging**:  
     All transactions are logged in the audit trail for compliance and tracking purposes.

  8. **Error Handling**:  
     If the transaction fails due to insufficient funds, network issues, or incorrect account details, the system will notify the user with specific error messages, and no changes will be made to the account balances.

### 8.3 Use Case: View Transaction History

- **Summary**:  
  Users can view their complete transaction history for all their accounts.

- **Steps**:
  1. **Account Selection**:  
     The user selects the account for which they wish to view the transaction history.

  2. **Data Retrieval**:  
     The system retrieves all transactions related to the selected account from the database, including deposits, withdrawals, transfers, and any fees or charges.

  3. **Display Transactions**:  
     The transactions are displayed in chronological order with relevant details such as date, amount, type (credit or debit), destination/source, and current balance.

  4. **Filtering and Search**:  
     Users have the option to filter transactions based on date range, transaction type, or amount, and can also search for specific transactions using keywords.

  5. **Export Option**:  
     Users can export the transaction history as a PDF or Excel file for their records or for printing.

  6. **Error Handling**:  
     If the system cannot retrieve the data (e.g., due to a network issue), an appropriate error message will be displayed, and the user will be prompted to try again later.

  7. **Security Considerations**:  
     The system ensures that only the owner of the account can view the transaction history by enforcing authentication and role-based access control.

### 8.4 Use Case: Manage User Profile

- **Summary**:  
  Users can update their personal information, such as address, phone number, or email, through the banking platform.

- **Steps**:
  1. **User Authentication**:  
     The user must log in using their credentials and pass multi-factor authentication to access profile management features.

  2. **Access Profile Settings**:  
     The user navigates to the "Profile Settings" page.

  3. **Edit Information**:  
     The user can update fields like phone number, email address, home address, and contact preferences.

  4. **Validation**:  
     The system validates the new information (e.g., email format, phone number length) to ensure data correctness.

  5. **Save Changes**:  
     Upon successful validation, the user confirms the changes, and the system updates the user profile in the database.

  6. **Confirmation**:  
     A confirmation message is displayed, and a notification email is sent to the user detailing the changes made.

  7. **Error Handling**:  
     If validation fails, an error message is displayed, indicating which fields need correction.

## Entity-Relationship Diagram
<img width="247" alt="Screenshot 2024-10-14 at 20 17 26" src="https://github.com/user-attachments/assets/9795826a-b1ba-43c4-bde0-d10a488b55a4">

## Data Flow Diagram
<img width="643" alt="Screenshot 2024-10-14 at 20 24 55" src="https://github.com/user-attachments/assets/96eef78d-3885-4a6a-88f9-e3a211b4c6bf">


## 9. Software Quality Assurance (SQA) Requirements

### 9.1 Quality Plan

- **Change Control**:  
  All code changes must undergo a structured review process to ensure adherence to coding standards and functionality requirements. The project manager is responsible for final approval before deployment, with every significant change requiring peer review. Changes are documented, reviewed, and approved using GitHub pull requests to ensure that all updates to the system are traceable and auditable.

- **Configuration Management**:  
  GitHub serves as the version control system to manage changes across the source code, configurations, and deployment scripts. Git branches are utilized to distinguish between various development, testing, and production environments, reducing the risk of unintentional updates to production systems. Version tags are assigned for major releases, and detailed commit messages help in tracking the progress and history of changes effectively.

- **Release Control**:  
  Each release cycle follows a defined sequence, beginning with a thorough testing phase in the staging environment. Staging mirrors production and allows for real-world testing without affecting live users. Before deployment, the software undergoes functional testing, security testing, and end-to-end integration testing to minimize defects and ensure stability. A rollback plan is also created for every release to revert to a stable state in the event of a failure.

### 9.2 Test Plan

- **Testing Approach**:  
  The testing approach includes Unit Testing, Integration Testing, and Performance Testing for each feature developed in the system:

  - **Unit Testing**:  
    Individual functions and components are tested to verify that they work correctly in isolation.

  - **Integration Testing**:  
    Modules are combined and tested as a group to identify issues related to interaction between different system components.

  - **Performance Testing**:  
    The system's responsiveness and stability are evaluated under various workloads to ensure that performance targets are met.

- **Tests to be Performed**:

  - **Functional Testing**:  
    - Tests will be conducted to verify that the core functionalities, such as account management, fund transfers, and user registration, work as expected.
    - Ensures compliance with functional requirements, checking all scenarios, including positive and negative paths.

  - **Security Testing**:  
    - Security testing includes testing the system's encryption for data at rest and in transit using AES-256.
    - Multi-factor authentication (MFA) mechanisms will be tested to validate user access control.
    - Penetration tests will be carried out to identify potential vulnerabilities.

  - **Load Testing**:  
    - Load testing will be carried out to assess the system's scalability and performance under expected and peak loads.
    - Simulated scenarios will include concurrent logins, high-volume transactions, and data export activities to ensure the system can handle a significant number of users without degradation of performance.

- **Testing Tools and Techniques**:

  - **Unit Testing**:  
    Jest is used for Vue components to ensure individual functionalities perform as intended.

  - **Integration Testing**:  
    Postman and Selenium are employed to simulate requests and validate end-to-end workflows, ensuring that various services in the application interact correctly.

  - **Performance Testing**:  
    Apache JMeter and Locust are used to stress test the server, database, and client components, ensuring that the system remains stable under high usage.

- **Testing Environments**:

  - **Local Development**:  
    Developers perform unit tests on their local machines to validate the functionality before submitting changes.

  - **Staging Environment**:  
    Integration, performance, and security tests are conducted in a cloud-based environment mirroring the production setup. This allows the team to ensure that the software works in a controlled environment.

  - **User Acceptance Testing (UAT)**:  
    UAT is performed to validate that the system meets user needs and requirements. Users are involved in testing specific workflows and features, providing direct feedback on usability and performance.

- **Defect Tracking and Resolution**:

  - Defects found during testing are logged in an issue-tracking tool (e.g., GitHub Issues).
  - Issues are assigned a severity level (e.g., critical, major, minor) and are triaged for resolution.
  - Developers work on resolving high-priority defects first, ensuring that critical bugs are addressed before deployment.

- **Test Coverage Requirements**:

  - All code must be covered by unit tests with at least 85% code coverage.
  - Integration tests should cover at least 90% of user workflows, while performance tests should cover 100% of core functionality under a full load.
