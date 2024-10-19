# Create Triage
![create](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/activityDiagrams/Copy%20of%20create%20triage%20application%20sequence%20diagram.drawio.png)
## Create Triage Textual Description:
This create triage sequence diagram represents the steps a patient goes through to manage their triage application on a website. Initially, the patient creates a triage application, which is sent to the server to be processed. The server then processes the application, updating the triage order. The patient can later edit their application, and these changes are again processed by the server to update the triage order. If the patient decides to delete the triage application, the system removes the application from their profile and deletes it from the server entirely.
# Login
![login](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/activityDiagrams/Copy%20of%20loginSequenceDiagram.drawio.png)
## Login Textual Description:
This login sequence diagram shows the login process for a patient. The patient enters their login information (email and password) on the website, which is sent to the server for validation. The server checks the credentials against the database. If the credentials match, the server retrieves the patient’s account information and any associated triage applications from the database, which are then sent back to the website, allowing the patient to access their account.
# Notify Patient
![notify](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/activityDiagrams/Copy%20of%20notifyPatient.drawio.png)
## Notify Patient Textual Description:
In the Notify Patient sequence diagram the Nurse request a notification for a patient, and the website passes this request to a server. The server then sends the notification to the patient with several possible  options, like visiting a general practitioner (GP), contacting a hotline, or going to the emergency room (ER). If the notification is to contact the hotline, a phone number is given.
# View Clinic
![View](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/activityDiagrams/Copy%20of%20view%20Clinic%20Sequence%20diagram.drawio.png)
## View Clinic Textual Description:
In the View Clinic sequence diagram the patient checks the capacity of nearby clinics. They send a request through the website, which forwards it to a server. The server then sends back the clinic's available capacity to the patient.
# View Triage
![View2](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/activityDiagrams/Copy%20of%20view%20triage%20sequence%20diagram.drawio.png)
## View Triage Textual Description:
In the View Triage sequence diagram the Nurse can access the triage application through the website, which connects to a server. The server retrieves the triage information and shows it to the Nurse.  The Nurse can also update their triage order. They send an update request through the website, which passes it to the server, updating the triage order. The Nurse can also delete triage applications. A delete request is sent from the website to the server, which removes the application from the system.