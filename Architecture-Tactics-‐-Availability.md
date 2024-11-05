Work through the checklist to decide how to address your system's quality attribute of Availability. Select appropriate architectural tactics to ensure availability based on your decisions. Your architecture should use at least five architectural availability tactics. Implement the code for these five architectural tactics in your project. On your Wiki, create a section "Architecture Tactics - Availability" where you:

![Screenshot 2024-10-28 111529](https://github.com/user-attachments/assets/2d428be7-cf89-4ac5-aa54-8b1df7a84565)

# Checklist:
(1) include your checklist
### 1. Effectiveness
- **Definition**: Measures how well the tactic contributes to system availability and reliability.
- **Considerations**: 
  - Does the tactic prevent downtime or data loss during peak usage times?
  - Is there a clear correlation between the tactic's implementation and the reduction of service interruptions?

### 2. Simplicity
- **Definition**: Assesses the straightforwardness of implementing and understanding the tactic.
- **Considerations**: 
  - Is the tactic easy for the development team to implement without extensive training?
  - Can stakeholders easily comprehend the purpose and functionality of the tactic?

### 3. Scalability
- **Definition**: Evaluates the tactic's ability to adapt to increased user load or system complexity.
- **Considerations**: 
  - Will the tactic remain effective as the number of concurrent users increases, especially during high-demand periods in a medical triaging application?
  - Are there potential bottlenecks that could hinder scalability, such as database limitations or network latency?

### 4. Maintainability
- **Definition**: Looks at how easy it is to maintain and update the tactic over time.
- **Considerations**: 
  - Can the tactic be modified or extended without significant refactoring?
  - Are there established procedures for monitoring and maintaining the tactic to ensure ongoing effectiveness?

### 5. Monitoring and Feedback
- **Definition**: Examines whether the tactic provides mechanisms for monitoring performance and collecting user feedback.
- **Considerations**: 
  - Are there monitoring tools in place to track the performance and impact of the tactic on system availability?
  - How is user feedback collected regarding the usability and effectiveness of the tactic?
  - Is there a process for using this feedback to iteratively improve the tactic?

### 6. Compliance and Security
- **Definition**: Evaluates the tactic’s adherence to medical regulations and data security protocols.
- **Considerations**: 
  - Does the tactic comply with relevant healthcare regulations, such as HIPAA in the U.S.?
  - How does the tactic ensure the security of sensitive patient information during logging, monitoring, and data transmission?

### 7. User Experience
- **Definition**: Assesses how the tactic impacts the overall user experience of the medical triaging web application.
- **Considerations**: 
  - Does the tactic enhance the ease of use and accessibility of the application for patients and healthcare providers?
  - Are there any trade-offs between availability and user experience, such as potential delays in feedback or information retrieval?


# Architecture Tactics:
(2) the architecture tactic you selected
* TimeStamp: Used for logging when triage applications were submitted
* Condition Monitoring: For example: Checking for login credentials being correct 
* Exception Detection: When conditions aren't met exceptions will be thrown and therefore need to be handled
* Ping: Will ping hospitals, requesting for updates on wait times periodically
* Exception Prevention: Input options for symptom body location will be a drop-down option meaning no wrong inputs can be made, resulting in exception prevention. 

# Design Manifestation:
(3) how this tactic is manifested in your design

## 1. TimeStamp
- **Implementation**: Each triage application includes a timestamp to log when it was submitted.
- **Code Example**: In the `triageApplication.ts` interface file, the timestamp is added when creating a new triage object:
![Screenshot 2024-11-04 205134](https://github.com/user-attachments/assets/28aeaed3-eeef-4ac6-a9f1-25d1994a15d0)
- **Impact**: This provides a historical record of when applications were submitted, aiding in tracking and management.

## 2. Condition Monitoring
- **Implementation**: The application checks for the correctness of login credentials during user login attempts.
- **Code Example**: The `/login` endpoint processes login requests and could include condition checks:
    ```javascript
    app.post('/login', (req, res) => {
        const { username } = req.body; // Get the username from the request body
        // Check for valid credentials (dummy example, replace with actual validation)
        if (isValidUser(username)) {
            // Proceed with login
        } else {
            res.status(401).json({ status: 'rejected', message: 'Invalid credentials' });
        }
    });
    ```
- **Impact**: This ensures that only authenticated users can access certain functionalities of the application.

## 3. Exception Detection
- **Implementation**: The application detects when required conditions are not met, such as an invalid application name during updates or deletions.
- **Code Example**: In the `/updateApplication` endpoint, if the application name is not found:
    ```javascript
    if (appIndex === -1) {
        res.status(404).json({ status: 'rejected', message: 'Application not found' });
    }
    ```
- **Impact**: This allows the application to respond appropriately when operations fail due to missing or incorrect data.

## 4. Ping
- **Implementation**: Function operates at a periodic interval of 5 seconds, generating and printing a simulated random Emergency Department (ED) load wait time to the terminal. 
- **Code Example**: 
    ```typescript
    public ping() {
      setInterval(() => {
        const waitTime = Math.floor(Math.random() * 3) + 1;
        console.log(`Current ED wait time is approximately ${waitTime} hour(s).`);
      }, 5 * 1000);
    }
    ```
- **Impact**: Simulates sending periodic ping requests to the ED load status external service, checking that it works by retrieving load status data.

## 5. Exception Prevention
- **Implementation**: Input fields for symptoms and conditions use drop-down selections where possible to prevent incorrect data entry.
- **Code Example**: While your provided code does not currently include a dropdown for symptoms, you could implement it in the HTML form:
    ```html
    <div class="field">
        <label for="symptom-select">Select Symptom:</label>
        <select id="symptom-select">
            <option value="headache">Headache</option>
            <option value="fever">Fever</option>
            <option value="nausea">Nausea</option>
            <!-- Add more symptoms as needed -->
        </select>
    </div>
    ```
- **Impact**: Using drop-down menus minimizes the risk of user error by restricting input options, thus preventing exceptions from invalid entries.



# Testing:
(4) how you plan to test whether your quality attribute objective will be met

To ensure that the quality attribute objectives for availability in the medical triage application are met, we will implement a comprehensive testing strategy that prioritizes holistic testing and User Acceptance Testing (UAT). Here’s how we plan to approach it (including future testing possibilities):

## 1. Holistic Testing

- **Integration Testing**: 
  - Conduct tests to ensure that all components (frontend, backend, and data storage) interact correctly.
  - Validate data flow through the application, such as logging timestamps when submissions are made or during user logins.

- **System Testing**: 
  - Perform end-to-end testing of the application to verify that it meets functional requirements under various conditions.
  - Test scenarios include creating, updating, and deleting triage applications and checking responses to incorrect inputs or missing data.

- **Load Testing**: 
  - Simulate multiple users accessing the application simultaneously to ensure it can handle expected traffic without performance degradation.
  - Identify potential bottlenecks or failures in availability during peak usage.

## 2. User Acceptance Testing (UAT)

- **Stakeholder Involvement**: 
  - Engage actual users, including medical staff and administrative personnel, to perform real-world testing of the application.
  - Verify that the application meets their needs and expectations for usability and functionality.

- **Feedback Mechanism**: 
  - Implement a structured feedback process during UAT where users can report issues, suggest enhancements, and assess the clarity of error messages and guidance provided by the application.

- **Iterative Improvements**: 
  - Make necessary adjustments to the application based on UAT feedback before final deployment.
  - Refinements may include improving the UI for input fields, enhancing error handling, or adjusting workflows based on user suggestions.

### Note on Time Constraints
Given the tight timeline for the project, conducting extensive user testing may prove challenging. We will prioritize feedback from available stakeholders and leverage any existing user insights to inform our UAT process. 
