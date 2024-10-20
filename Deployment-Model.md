# Deployment Model
![deployment.drawio.png](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/deployment.drawio.png)
## Deployment Model Textual Description:
The deployment model diagram illustrates the physical architecture of the triage application system. The hardware nodes of the system include:
* The central triage server, which contains databases for triage applications and user account information.
* The PC Client Machine, which acts as the user's device for accessing the system via web interfaces.

The central triage server has several external systems and devices linked to it:
 
* A location server for location and ER load information.
* An authentication server for handling authentication (MFA/2FA) during account-related processes. 
* A medical history database that transers patient medical history to assist triage creation.
 
The central triage server hosts and executes the application server responsible for triage notifications. The PC client machine deploys the software responsible for the user interfaces for both the triage management and account management web services. These web servers are responsible for user interaction with the triage and account data stored on the central triage server. Additionally, the triage management web server communicates with the notification system application hosted on the central triage server, sending relevant triage data to generate notifications for the user.