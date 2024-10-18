# State Models
## Create Triage
![State Model](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/StateMachine_Create.drawio.png)
### Create Triage Textual Description:
This diagram outlines the process of a patient creating a triage application within the healthcare system. Initially, the patient accesses the application interface, where they can fill out necessary fields related to their health status and symptoms. Once the fields are completed, the application checks for any missing information. If all fields are filled, the application is submitted for processing. If any discrepancies are found during this stage, the patient is prompted to rectify the errors before resubmitting. The process culminates in the creation of a triage application that is recorded within the system, indicating that the patient is now in the queue for evaluation.

## Login
![State Model](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/StateMachine_Login.drawio.png)
### Login Textual Description:
The login state machine diagram details the authentication process for patients accessing their healthcare account. The patient initiates the login by entering their credentials, which are validated against the system's records. If the credentials are correct, the system grants access to the patient's dashboard, allowing them to navigate further into their triage applications and health information. Conversely, if the login attempt fails due to incorrect credentials, the system notifies the patient with an "invalid login" message, prompting them to retry or reset their password. This diagram emphasizes the importance of secure access to sensitive health information.

## Notifications
![State Model](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/StateMachine_Notification.drawio.png)
### Notification Textual Description
This diagram focuses on the workflow for notifying patients about their triage status and recommendations based on their health needs. Upon the completion of a triage assessment, the system determines the type of notification to be sent, which may vary depending on the urgency of the patient's condition. The notification can inform the patient about next steps, such as visiting a specific care facility or contacting a healthcare worker. The system checks whether the patient has consented to receive notifications and whether the information is updated in real-time. If all criteria are met, the notification is dispatched, ensuring that the patient receives timely and relevant information about their health status.

## Process Order
![State Model](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/StateMachine_Order.drawio.png)
### Process Order Textual Description:
This state machine diagram illustrates the steps involved in processing a triage order. After a triage application is submitted, the healthcare system begins the order processing phase, where the triage details are analyzed by healthcare workers. The order is verified for accuracy, and healthcare workers have the option to approve, modify, or reject the order based on the provided information. The system updates the status of the triage order accordingly, and if necessary, further instructions may be sent to the patient regarding their treatment plan or next steps. This diagram encapsulates the critical interaction between healthcare workers and the system in ensuring patient care continuity.

## Update Application
![State Model](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/StateMachine_Update.drawio.png)
### Update Application Textual Description:
This diagram describes the procedure for updating an existing triage application. The process starts when a patient decides to modify their previously submitted application, which involves editing certain fields or adding new symptoms. The system verifies that the updated information complies with submission guidelines. If the updates are valid, the application is resubmitted for processing, and the patient's triage status is adjusted accordingly. Additionally, the patient may receive confirmation about the successful update of their application, reinforcing communication between the system and the patient regarding any changes in their health status. This flow underscores the dynamic nature of triage applications in adapting to patients' evolving needs.
