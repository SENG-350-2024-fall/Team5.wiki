# Context DFD
![Context DFD](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/ContextDFD.drawio.png)
## Context DFD textual description
Context level DFD. This diagram shows a very bare version of the system with the most critical features: applying for triage and receiving professional advice.

# DFD Level 0
![DFD 0 drawio](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/DFD0.drawio.png)
## DFD level 0 textual description
Level 0 shows an overview of core processes of the system.  
1.Register Account  
A patient will regiester an account by inputting the required information.  
4.User Login  
All actors must login. A patient will login with their PHN and their chosen password at the time of 1. Register Account.  
Health professionals will login with a given 'work identifier' and a chosen password.  
2.Create Triage Application  
Once a patient has logged in (4), the patient may fill out a triage application form  
6.View Triage Application  
A health professional will review the triage application then notify the patient for diagnosis and/or treatment.  
3.Notify Patient  
A nurse will notify the patient on proper procedure following the triage review (6)  
5.View Clinic Capacity  
If the diagnosis is not urgent, the patient can view nearby clinic capacity to choose a clinic to visit.


# DFD Level 1
![DFD 1 drawio](https://github.com/SENG-350-2024-fall/Team5/blob/main/Milestone2/Diagrams/pngs/DFD1.drawio.png)
## DFD level 1 textual description
Databases: Clinic Capacity, Triage Database, Account Database  
Clinic Capacity: this database will be an external information source.  
Triage Database: this database will store triage forms.  
Account Database: this database will store user account information.  