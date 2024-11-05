For your project, identify and plan at least five design patterns in your design and system. It should be a pattern that you implement. On your Wiki, create a section, "Design Patterns," where you describe each design pattern in general and how they manifest in your design and system. Implement the code for these five design patterns in your project.




**Observer Pattern - For Patient Notifications**
_Use case:_ Notify the patient about their triage status or when it’s time to visit the ED. The system automatically notifies patients when updates occur.
_Why:_ The observer pattern fits because it allows the system to monitor changes to a patient's triage status. When an update happens (like their position in the triage order), the system notifies observers (patients) automatically.

**Factory Method Pattern - For Creating Different Triage Applications**
_Use case:_ When patients fill in their triage application, they may have different needs based on symptoms, severity, or types of care required (ER vs. GP).
_Why:_ The factory method can create specific types of triage applications based on different patient symptoms and their needs. It encapsulates the creation logic and allows the system to generate tailored applications for virtual vs. in-person triage.

**Strategy Pattern - For Determining Patient's Course of Action After Triage**
_Use case:_ The system decides whether a patient should visit the ED, go to a GP, take over-the-counter medication, or contact a hotline based on their triage result.
_Why:_ Strategy allows different algorithms (i.e., ED visit, GP visit, home care) to be selected dynamically depending on the patient's triage outcome. Each of these decisions can be represented as a different strategy.
_Implementation Overview:_
- The application determines a patient's course of action for treatment based on the submitted triage application.
- Can be determined by things such as pain level and location.

**State Pattern - For Managing Triage Application States** [Muntaj]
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
_Use case: _The system interacts with multiple databases to handle patient information, triage records, and status updates.
_Why: _A facade pattern can simplify the complex interactions between the system and its underlying databases. This allows the triage system to perform tasks like fetching or updating records through a single interface, hiding the complexity of various database queries.

The **TriageController class** provides a simplified interface to interact with various operations on TriageApplication and its related entities (like symptoms). It aggregates and manages complex logic associated with reading, creating, updating, and deleting data in one place, giving a single entry point to interact with TriageApplication objects.

**Characteristics of the Facade Pattern in This Code:**
Simplified Interface: The TriageController organizes multiple complex operations into a set of cohesive, higher-level methods (getTriageApplicationById, createTriageApplication, updateSymptom, etc.) for managing TriageApplication objects and related data.
**Encapsulation of Complexity:** It hides the intricacies of data access (such as loading and writing to JSON files) and manages the internal details. Other parts of the system can use TriageController without worrying about how the data is stored or accessed.
While the TriageController also centralizes data-related operations like the Repository Pattern, its focus on offering a straightforward API for multiple operations aligns more with the Facade Pattern.

