# Problem Overview

Healthcare environments face significant challenges in managing patient data and facilitating interactions between healthcare providers. Traditional systems often struggle to balance accessibility, security, and efficient communication, leading to:

- Delays in patient care
- Miscommunication between staff
- Breaches in patient privacy

Hospitals and clinics handle vast amounts of sensitive patient data, requiring a solution that ensures both timely decision-making and secure management of that data. Existing systems often fail to integrate effectively across different roles—patients, doctors, nurses, and administrative staff—leading to inefficiencies, treatment delays, and potential errors in patient care.

**Mister ED** addresses these issues by providing a modular, role-based system that streamlines the management of patient interactions and triage processes. The system automatically triages patients upon submitting their applications, determining the appropriate course of action, whether directing them to the correct clinic or advising them to contact a hotline.

---

## System Overview

Mister ED is designed to serve healthcare environments by managing interactions between different user types—patients, doctors, nurses, receptionists, and other staff members. Its core features include:

- **Secure User Authentication:** Ensuring only authorized access for each role.
- **Role-Based Access Control:** Tailored views and permissions for different types of users.
- **Notification System:** Facilitates real-time communication with global, role-specific, and private notifications.
- **Triage Management:** Automatically evaluates patient conditions and suggests actions such as clinic visits or hotline contact.

The system integrates seamlessly with existing hospital infrastructures, such as appointment scheduling and electronic medical records (EMR), enabling a comprehensive solution for managing patient care. By centralizing patient data and interactions, **Mister ED** improves operational efficiency, reduces errors, and enhances patient care outcomes.

---

## Context

Mister ED operates within the highly sensitive healthcare domain, where confidentiality, accuracy, and operational efficiency are paramount. The system must handle large volumes of sensitive data while ensuring compliance with privacy regulations (e.g., HIPAA in the U.S.). The healthcare environment is dynamic, with patient conditions, medical records, and staff availability changing frequently, so the system must offer:

- **Real-Time Updates:** Ensuring timely data flow and decision-making.
- **Secure, Flexible Communication:** Facilitating seamless interaction between various user roles.

Key aspects of the system’s operational context include:

- **Multiple User Roles:** Distinct access levels for patients, doctors, nurses, and administrative staff.
- **Dynamic Healthcare Environment:** Frequent changes in patient conditions and staff availability.
- **Integration with Existing Systems:** The ability to work with other hospital systems, like EMRs and appointment scheduling tools.

To handle these challenges, the system must be scalable to accommodate an increasing volume of users and patient data over time.

---

## Requirements

The design of **Mister ED** is guided by the following key objectives:

1. **Data Protection and Compliance**
   - Ensure patient data is handled securely and confidentially, adhering to legal frameworks like HIPAA and other relevant regulations.
   - Implement comprehensive access controls and encryption for sensitive data.

2. **System Growth and Efficiency**
   - Design the system to scale seamlessly, handling increasing volumes of user and patient data with high responsiveness and efficiency.
   
3. **System Resilience and Uptime**
   - Guarantee continuous service availability with high fault tolerance and backup mechanisms to ensure that the system operates without interruption.

4. **Adaptability and Customization**
   - Allow for easy adjustments to meet evolving healthcare needs, regulatory changes, and integration of new technologies or systems.

5. **Cross-Platform Compatibility**
   - Ensure smooth interoperability with existing healthcare systems, including EMRs, appointment scheduling platforms, and other medical tools.

# Solutions Overview

## Architectural Approaches

The Mister ED system leverages modern software design principles to meet its functional and non-functional requirements effectively:

- **High Availability and Fault Tolerance**  
  Redundancy and failover mechanisms ensure continuous service. Features like load balancing, backup systems, and automated recovery contribute to a highly available and fault-tolerant system.

- **Microservices**  
  Components are built as microservices, enabling independent development, scaling, and deployment. This design promotes resilience and simplifies the integration of new features.

- **Role-Based Access Control (RBAC)**  
  Access privileges are tied to user roles, preventing unauthorized access and ensuring sensitive data is accessible only to relevant users.

- **Event-Driven Architecture**  
  By adopting an event-driven model, the system ensures that critical updates (e.g., triage application status or notifications) are propagated to the relevant users in real-time.

- **Modular Architecture**  
  The system is divided into modular components, each addressing specific functionalities. This approach supports flexibility, maintainability, and easier updates.

---

## Design Patterns Used

The architecture incorporates several proven design patterns for enhanced robustness and maintainability:

- **Observer Pattern**  
  Ensures real-time communication by notifying dependent components or users of relevant changes or updates.

- **Singleton Pattern**  
  Provides a single instance for essential services like logging or configuration, ensuring consistency throughout the application.

- **Strategy Pattern**  
  Enables dynamic selection of algorithms or workflows, allowing the system to adapt to different scenarios.

- **Facade Pattern**  
  Simplifies complex interactions by offering a unified interface, improving modularity and ease of use.

- **State Pattern**  
  Manages the transitions between different states in the application, ensuring smooth and predictable workflows.

---

## Analysis Results

The architectural analysis of the Mister ED system has identified several key insights driving design decisions:

- **Real-Time Responsiveness**  
  The event-driven architecture allows the system to handle real-time updates effectively. This ensures that users receive critical alerts, such as triage updates or notifications, without delay.

- **Scalability to Support Growth**  
  As healthcare environments expand, the system's modular design, cloud-based deployment, and microservices architecture ensure it can scale seamlessly to handle additional users and data.

- **Seamless Integration with External Systems**  
  Service-oriented architecture (SOA) enables interoperability with other healthcare systems like electronic health records, scheduling platforms, and third-party tools.

- **Usability Across Roles**  
  The user interface is tailored to different roles (patients, doctors, etc), ensuring it remains intuitive and straightforward for each user type.

---

## Mapping Requirements to Architecture

The following use case diagram illustrates the high-level system functional requirements:

![Activity](https://github.com/SENG-350-2024-fall/Team5/blob/main/useCaseDiagrams/OpUseCaseDiagram.drawio.png) <br />
![Activity](https://github.com/SENG-350-2024-fall/Team5/blob/main/useCaseDiagrams/UseCaseDiagram.drawio.png) <br />
![Activity](https://github.com/SENG-350-2024-fall/Team5/blob/main/useCaseDiagrams/NurseUseCaseDiagram.drawio.png) <br />
![Activity](https://github.com/SENG-350-2024-fall/Team5/blob/main/useCaseDiagrams/DocUseCaseDiagram.drawio.png) <br />


Below is a textual mapping of the primary functional requirements to the roles and their interactions with the system:

---

### **Patient Use Case**

**Description**:  
The Patient can log in to their account to access their health information and services. They are responsible for creating triage applications, receiving notifications about their health status, and viewing clinic capacities.  

**How Addressed**:  
- Secure user authentication ensures only authorized access.  
- A simple and intuitive interface allows patients to submit triage applications and view updates.  
- Notifications provide timely updates, guiding patients to the appropriate clinic, hospital, or hotline based on their application.  

---

### **Nurse Use Case**

**Description**:  
The Nurse is tasked with managing triage applications, determining the appropriate actions for patient care, and sending out patient notifications. This includes updates such as ER load statuses or instructions to visit a specific clinic or call a hotline.  

**How Addressed**:  
- Role-based access ensures nurses can review and update only relevant applications.  
- Notifications allow real-time communication with patients about next steps or urgent instructions.  
- Efficient management tools streamline the review and prioritization of triage applications.  

---

### **Hotline/Call Operator Use Case**

**Description**:  
The Hotline/Call Operator interacts with the system to access and manage triage applications. This role involves reviewing application details and taking actions such as deleting applications when necessary.  

**How Addressed**:  
- Dedicated access to triage applications ensures focused workflows for operators.  
- Event-driven updates provide real-time insights into patient statuses and application details.  
- A straightforward interface allows operators to manage applications effectively.  

---

### **Doctor Use Case**

**Description**:  
The Doctor reviews triage applications submitted by patients. In addition to evaluating the applications, they have the authority to delete entries if necessary.  

**How Addressed**:  
- A role-specific interface ensures doctors can quickly access and review relevant applications.  
- Deletion authority allows for maintaining application integrity and removing incorrect or outdated submissions.  
- System notifications alert doctors of critical updates requiring immediate attention.  

---

### Summary of Role-Specific Functionalities

| **Role**               | **Primary Functionalities**                                                                 |
|-------------------------|--------------------------------------------------------------------------------------------|
| **Patient**            | Login, submit triage applications, receive notifications, view clinic capacities.           |
| **Nurse**              | Review and manage triage applications, send notifications, provide guidance to patients.    |
| **Hotline/Operator**   | Access and manage triage applications, including reviewing and deleting applications.        |
| **Doctor**             | Review and assess triage applications, delete applications as necessary.                    |




[SAD Home Page](https://github.com/SENG-350-2024-fall/Team5/wiki/Team5-SAD)