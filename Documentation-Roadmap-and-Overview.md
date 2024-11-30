## Purpose and Scope of the SAD

This wiki describes the architecture of the Mister Ed Triage System Application. The Triage Application is a digital web application that determines if users should visit an ER or pursue another course of action by completing a virtual triage. The Triage System is a TypeScript application that contains over 20 TypeScript source files for back-end processing and utilizes 4 HTML files for the front-end user interface. It uses web services to interact with external services, such as Google Maps, MFA providers and provincial health records.  

The architecture described here was reconstructed from the implementation artifacts of the Triage System, as well as documents that describe the design. Each of the various structures that comprise the Triage System, along with their respective elements, interactions, and contexts, are documented as an architectural view.


## How the SAD Is Organized

This SAD is organized into the following sections:
* This Documentation Roadmap and Overview provides information about this document and its intended audience. It provides the roadmap and document overview. This section describes how the SAD is organized, and where information may be found.
* Architecture Background provides information about the software architecture. It describes the background and rationale for the software and architecture. It explains the constraints and influences that led to the current architecture, and it describes the major architectural approaches that have been utilized in the architecture.
* Views describe each of the different structures that comprise the system. Module, C&C, and allocation views are used in this SAD.    
* Mapping Between Views specifies how elements in one view map to elements in another view.
* Glossary and Acronyms provides definitions of terms and technical jargon used throughout this document.


## How a View Is Documented

1. Primary Presentation
* Is usually graphical
* Should include a key that explains the notation
* Shows elements and relations among them
* Shows the information you want to convey about the view first
* Should identify elements that are external to scope of the view
   - If external entities are not clearly marked in the diagram, consider adding a context diagram 
2. Element Catalog
* Explains elements depicted in primary presentation and their properties
* Is usually a table with element name and textual description
* May contain interface documentation
* May contain behavior documentation
3. Variability Guide
* Points where system can be parameterized or reconfigured. Examples:
    - Number of instances in a pool
    - Support for plug-ins or add-ons
    - Support for different versions of OS, database server or runtime environment
* Maybe the view is a reference architecture
    - Provide guidelines to instantiate it
4. Other Information
* Description and rationale for important design decisions (including relevant rejected alternatives)
5. Parent View
* If the current view is the refinement of another view, indicate which one

## How Stakeholders Can Use the Documentation

### 1. Developers  
- **Purpose:** Understand the architectural structure to implement, debug, or extend features.  
- **Use:** Refer to the "Views" section for detailed diagrams of system components and their interactions. Use the "Mapping Between Views" section to understand dependencies and relationships between system layers.  
- **Outcome:** Streamlined development and effective troubleshooting.

### 2. System Architects  
- **Purpose:** Review and refine architectural decisions and ensure the system aligns with design constraints and goals.  
- **Use:** Refer to the "Architecture Background" for the rationale and influences behind the system’s design. Use the "Mapping Between Views" section to analyze dependencies and relationships between different structures.  
- **Outcome:** Informed architectural planning and strategic decision-making.

### 3. Users  
- **Purpose:** Gain a high-level understanding of the application’s purpose and functionality.  
- **Use:** Consult the "Documentation Roadmap and Overview" for an explanation of the system's goals and structure. The "Glossary and Acronyms" section clarifies technical terms for easier understanding.  
- **Outcome:** Better comprehension of the system's capabilities and effective usage.

### 4. Testers/Quality Assurance Teams  
- **Purpose:** Identify key areas of the system for validation and testing.  
- **Use:** Use the "Views" section to identify components and their interactions for integration testing. The "Mapping Between Views" section highlights dependencies that may require additional test coverage.  
- **Outcome:** Comprehensive test plans and improved system reliability.

[SAD Home Page](https://github.com/SENG-350-2024-fall/Team5/wiki/Team5-SAD)