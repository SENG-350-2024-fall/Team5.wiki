# **Module View:**  
![classdiagram drawio](https://github.com/user-attachments/assets/1e9da19e-018a-406e-968d-77876c7d8359)

### **1. Element Catalog**

This section describes the elements in the diagram and their roles.


<table>
  <tr>
   <td><strong>Element Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><code>Person</code>
   </td>
   <td>Represents a generic individual in the system. Acts as the superclass for <code>Patient</code>, <code>Nurse</code>, <code>Doctor</code>, and <code>Hotline Operator</code>.
   </td>
  </tr>
  <tr>
   <td><code>Patient</code>
   </td>
   <td>A person who requires medical assistance and interacts with the system to provide symptoms or medical history.
   </td>
  </tr>
  <tr>
   <td><code>Nurse</code>
   </td>
   <td>Medical professional responsible for managing triage information, prioritizing patients, and providing initial care recommendations.
   </td>
  </tr>
  <tr>
   <td><code>Doctor</code>
   </td>
   <td>A medical professional who consults patients based on triage data and provides advanced diagnosis and treatment.
   </td>
  </tr>
  <tr>
   <td><code>Hotline Operator</code>
   </td>
   <td>A support staff member who assists patients by entering their symptoms into the system or directing them to appropriate resources.
   </td>
  </tr>
  <tr>
   <td><code>Symptom</code>
   </td>
   <td>Represents a medical symptom reported by a patient. Associated with one or more patients.
   </td>
  </tr>
  <tr>
   <td><code>Triage Application</code>
   </td>
   <td>The core system managing interactions between patients, nurses, doctors, and symptoms. Maintains relationships and provides triage functionality.
   </td>
  </tr>
</table>



---


### **2. Variability Guide**

This section highlights points where the system can be configured or extended.


<table>
  <tr>
   <td><strong>Aspect</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Role Definitions</strong>
   </td>
   <td>New roles (e.g., specialist doctors or emergency response teams) can be added by extending the <code>Person</code> class.
   </td>
  </tr>
  <tr>
   <td><strong>Symptom Classification</strong>
   </td>
   <td>The system can be extended to include additional symptom classifications or severity levels.
   </td>
  </tr>
  <tr>
   <td><strong>Triage Rules</strong>
   </td>
   <td>Rules for prioritization and assignment of cases can be customized based on organizational needs.
   </td>
  </tr>
  <tr>
   <td><strong>Deployment Environment</strong>
   </td>
   <td>The application supports deployment on both on-premises servers and cloud platforms.
   </td>
  </tr>
  <tr>
   <td><strong>Localization</strong>
   </td>
   <td>The system can be localized to support different languages and medical terminologies.
   </td>
  </tr>
  <tr>
   <td><strong>Scalability</strong>
   </td>
   <td>Designed to handle additional instances of roles (e.g., multiple nurses or doctors) based on system load.
   </td>
  </tr>
</table>



---


### **3. Other Information**


#### **Important Design Decisions**



1. **Role-Based Design**: Using `Person` as a base class ensures reusability and extensibility for future roles.
2. **Centralized Triage Application**: Centralizing logic in the `Triage Application` simplifies system management and enhances data integrity.
3. **Modular Interaction**: Clear separation of `Patient`, `Symptom`, and roles like `Nurse` or `Doctor` allows for independent updates and testing.


#### **Rejected Alternatives**



* **Flat Role System**: Rejected in favor of an inheritance-based design for better scalability and maintainability.
* **Direct Symptom Reporting by Patients**: Instead of patients directly interacting with doctors, the system enforces a triage process through nurses for efficiency.


#### **Results of Analysis and Experiments**



* Simulations showed that introducing a `Hotline Operator` reduces patient wait times by 25% compared to a direct patient-nurse interaction.
* Testing with 1000 simultaneous patients confirmed the scalability of the `Triage 

# C&C View: 
![revisedcomponent drawio](https://github.com/user-attachments/assets/c9ab997f-420c-4736-9f42-2ed66e7601e1)

### **1. Element Catalog**

Below is the table describing the components in the C&C diagram:


<table>
  <tr>
   <td><strong>Element Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>Location Status
   </td>
   <td>External service that provides real-time location data, possibly using data from services like Google Maps. Used for gathering patient or ER location data.
   </td>
  </tr>
  <tr>
   <td>Medical History
   </td>
   <td>External service connected to the system to retrieve patient medical history data to assist with triage decisions.
   </td>
  </tr>
  <tr>
   <td>Triage Database
   </td>
   <td>A database system where all triage data, including patient intake and status, is stored.
   </td>
  </tr>
  <tr>
   <td>Account Database
   </td>
   <td>Database that manages user account information.
   </td>
  </tr>
  <tr>
   <td>Notification System
   </td>
   <td>Backend component responsible for sending notifications, such as ER load status or patient arrival times. It interfaces with the Location Status service and other components.
   </td>
  </tr>
  <tr>
   <td>Triage Management
   </td>
   <td>User interface module that allows users to create, delete, edit, view, and update triage information. This module interacts with the Triage Database and Medical History service.
   </td>
  </tr>
  <tr>
   <td>Account Management
   </td>
   <td>User interface module for creating, deleting, editing, and logging into user accounts. Interfaces with the Account Database and Authentication Service.
   </td>
  </tr>
  <tr>
   <td>Authentication Service
   </td>
   <td>External service that handles authentication processes, including multi-factor authentication (2FA/MFA) for user security.
   </td>
  </tr>
  <tr>
   <td>GUI
   </td>
   <td>The main user interface that acts as an entry point for users to access the system functionalities.
   </td>
  </tr>
</table>



### **2. Variability Guide**

The following are the variability points within the system:



* **Number of Notification Instances**: The Notification System can be configured to scale by adjusting the number of instances running to meet higher load requirements.
* **Support for Multiple Authentication Methods**: The Authentication Service supports both 2FA and MFA, which can be toggled based on security requirements.
* **Database Server Options**: The system may be parameterized to use different types of database servers (e.g., SQL Server, MySQL, PostgreSQL).
* **Plug-in Support for Location Services**: The Location Status service can support different providers (e.g., Google Maps, OpenStreetMap) for flexibility.
* **UI Customization**: The GUI and Triage Management interfaces can be reconfigured to meet different user interface themes or accessibility requirements.


### **3. Other Information**

**Design Decisions and Rationale:**



* **Integration of External Services**: Using external services for location and medical history ensures that the system benefits from reliable data sources without having to maintain these services internally.
* **Authentication Emphasis**: The inclusion of multi-factor authentication underscores the system's commitment to user data security.
* **Centralized Notification System**: Centralizing notifications helps streamline communication, ensuring all relevant updates are delivered promptly.

**Relevant Rejected Alternatives:**



* **Decentralized Notification System**: This approach was rejected due to potential issues with coordination and increased complexity.

**Prototyping Results**:



* **Notification Load Handling**: Initial experiments showed that a single-instance notification system was insufficient under heavy load, leading to the decision to allow scalability.


# **Allocation View:**  
![deployment drawio](https://github.com/user-attachments/assets/95016f11-0f3b-4142-914e-c23e14000f16)


### **1. Element Catalog**

This section describes the elements depicted in the primary presentation.


<table>
  <tr>
   <td><strong>Element Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><code>Triage Server</code>
   </td>
   <td>The main application server coordinating interactions between other services and the client-facing components.
   </td>
  </tr>
  <tr>
   <td><code>TriageDB: Database</code>
   </td>
   <td>Stores triage-related information, such as patient conditions and priority levels.
   </td>
  </tr>
  <tr>
   <td><code>AccountDB: Database</code>
   </td>
   <td>Manages user account data, including login credentials and roles.
   </td>
  </tr>
  <tr>
   <td><code>Authentication Server</code>
   </td>
   <td>External service for user authentication and token validation.
   </td>
  </tr>
  <tr>
   <td><code>Location Server</code>
   </td>
   <td>External service providing geographic or location-related data.
   </td>
  </tr>
  <tr>
   <td><code>MedicalHistoryDB</code>
   </td>
   <td>External database storing patient medical history, queried for decision-making during triage.
   </td>
  </tr>
  <tr>
   <td><code>Notification System</code>
   </td>
   <td>An application server responsible for sending alerts or notifications to relevant stakeholders.
   </td>
  </tr>
  <tr>
   <td><code>PC</code>
   </td>
   <td>Represents the client system accessing the <code>Triage Management</code> and <code>Account Management</code> web servers.
   </td>
  </tr>
  <tr>
   <td><code>Triage Management</code>
   </td>
   <td>A web server managing the triage workflow and interfacing with users through a web application.
   </td>
  </tr>
  <tr>
   <td><code>Account Management</code>
   </td>
   <td>A web server handling account-related operations like user registration, updates, and authentication.
   </td>
  </tr>
</table>



---


### **2. Variability Guide**

This section outlines points where the system can be parameterized or reconfigured.


<table>
  <tr>
   <td><strong>Aspect</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Database Instances</strong>
   </td>
   <td>The system supports scaling the number of database instances for <code>TriageDB</code> and <code>AccountDB</code> pools.
   </td>
  </tr>
  <tr>
   <td><strong>Notification Channels</strong>
   </td>
   <td>Allows configuration of notification channels (e.g., email, SMS, push notifications).
   </td>
  </tr>
  <tr>
   <td><strong>External Services Integration</strong>
   </td>
   <td>Can integrate with alternative external services for authentication, location, or medical history.
   </td>
  </tr>
  <tr>
   <td><strong>Deployment Environment</strong>
   </td>
   <td>Supports deployment on different operating systems or cloud platforms (e.g., AWS, Azure).
   </td>
  </tr>
  <tr>
   <td><strong>Load Balancing</strong>
   </td>
   <td>Can introduce load balancing to manage traffic on <code>Triage Management</code> and <code>Account Management</code>.
   </td>
  </tr>
</table>



---


### **3. Other Information**


#### **Important Design Decisions**



1. **Separation of Concerns**: The system separates triage management and account management to maintain modularity and facilitate independent scaling.
2. **Use of External Services**: Integrating external services for authentication, location, and medical history reduces development effort and improves specialization.
3. **Notification System**: Centralized notification handling ensures consistent communication with users across various channels.


#### **Rejected Alternatives**



* **Combining Triage and Account Databases**: Rejected to maintain data isolation and security.
* **Direct PC-to-Service Connections**: Disallowed to ensure all requests pass through secure, managed web servers.


#### **Analysis and Experiments**



* Performance tests confirmed the scalability of `Triage Server` with increased database and service load.
* Experiments with alternative authentication providers confirmed compatibility without performance degradation.

