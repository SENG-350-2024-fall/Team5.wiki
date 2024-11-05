**Strategy Pattern - For Determining Patient's Course of Action After Triage**

_Use case:_ The system decides whether a patient should visit the ED, go to a GP, take over-the-counter medication, or contact a hotline based on their triage result.

_Why:_ Strategy allows different algorithms (i.e., ED visit, GP visit, home care) to be selected dynamically depending on the patient's triage outcome. Each of these decisions can be represented as a different strategy.

_Implementation Overview:_
- The application determines a patient's course of action for treatment based on the submitted triage application.
- Can be determined by things such as pain level and location.

**State Pattern - For Managing Triage Application States**
 
_Use case:_ The triage application moves through different states: created, submitted, reviewed, updated, and resolved (or deleted). The nurse can also change its state manually.

_Why:_ The state pattern models the lifecycle of a triage application, where its behavior depends on its current state. For example, it behaves differently when submitted versus when reviewed by a nurse or when in the waiting state for a patient to be called.

_Implementation Overview:_
The implementation of the State Pattern in the triage application can be seen through the use of JavaScript functions that manage state transitions. For example:
- When the user fills out their symptoms and severity and clicks "Next," the application transitions from the "step-1" state to "step-2."
- Similarly, clicking "Next" again will move the application to "step-3," indicating that the user is ready to submit their application.
- Each state is represented in the HTML structure, where only the current active state is displayed to the user, while others remain hidden. 


**Singleton - For database**

_Use Case:_ When interacting with the app there needs to be a connection made to the app's database for use of login, registration, triage application creating, deletion, and notifications.
 
_Why:_ Only want one object interacting with the database at a time per use. Also don't want the object reconnecting and disconnecting from the database every time it makes a new call as this would put unnecessary strain on the database.
 
**Characteristics of the Singleton Pattern in This Code:**

If we were to implement a database for this project we chose Prisma to be used as our ORM. The Prisma Client object would be used to interact with the SQL database. Because it needs to establish a connection with the database when created we want to make sure it follows a singleton design pattern. This way, the database would not be overwhelmed with connections every time a query call is needed, nor would it need to disconnect every time a query is completed. As well, when running the application, we would only want one instance of the Prisma client created per user, therefore the singleton pattern also helps with that. In the code, the singleton pattern is created, however, the code is commented out as Prisma is not used in this project because we are just mocking the database using JSON files as requested by the professor. 

**Facade Pattern - For Interfacing with Databases (Customer Info and Triage Applications)**

_Use case:_ The system interacts with multiple databases to handle patient information, triage records, and status updates.

_Why:_ A facade pattern can simplify the complex interactions between the system and its underlying databases. This allows the triage system to perform tasks like fetching or updating records through a single interface, hiding the complexity of various database queries.

The **TriageController class** provides a simplified interface to interact with various operations on TriageApplication and its related entities (like symptoms). It aggregates and manages complex logic associated with reading, creating, updating, and deleting data in one place, giving a single entry point to interact with TriageApplication objects.

**Characteristics of the Facade Pattern in This Code:**

Simplified Interface: The TriageController organizes multiple complex operations into a set of cohesive, higher-level methods (getTriageApplicationById, createTriageApplication, updateSymptom, etc.) for managing TriageApplication objects and related data.
**Encapsulation of Complexity:** It hides the intricacies of data access (such as loading and writing to JSON files) and manages the internal details. Other parts of the system can use TriageController without worrying about how the data is stored or accessed.
While the TriageController also centralizes data-related operations like the Repository Pattern, its focus on offering a straightforward API for multiple operations aligns more with the Facade Pattern.

**Observer Pattern - For Notification System**

_Use Case:_ Patients need to be notified of changes made to their triage application in the application database, which determines when they can come to the emergency department. Additionally, patients need to be notified of the current emegernecy department load status wait time. 

_Why:_ Patients (observers) must be updated asynchronously on changes made to their triage application (observable) status in the database. All patients must receive the same update when their is a change in the ED load time from the external service.

The **NotificationController class** defines how triage notifications (observables) are contructed to be sent to users (observers) when there are changes to their application status or ED wait time. The class implements observer and observable interfaces, which are used to create notification receiver lists, add observers to these lists, and notify them of relevant updates.
 
**Characteristics of the Observer Pattern in this code:**
The TriageNotification class implements the observable interface through the following functions:
* setNotification(): When the triage status of an application is changed, all observer objects in the observer list will be notified.
* addObserver(): Adds a unique observer object to the observer list. 
* deleteObserver(): Removes a specifiedd observer object from the observer list.
* notifyObserver(): Sends update notifications to all observers in the list.

The TriageNotification class also implements ping() as an availibility tactic to simulate status requests from an external emergency department service. The NotificationDisplay class implements the observer interface by initializing an observer constructor that stores parsed user data from the registration database. It also includes an update() method, which retrieves data from the triage database and generates a notification to be displayed to each user based on the current triage status.


