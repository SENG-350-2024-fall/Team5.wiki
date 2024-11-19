*empty*

Module View:  
![classdiagram drawio](https://github.com/user-attachments/assets/1e9da19e-018a-406e-968d-77876c7d8359)


C&C View:  
![revisedcomponent drawio](https://github.com/user-attachments/assets/c9ab997f-420c-4736-9f42-2ed66e7601e1)


Allocation View:  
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

