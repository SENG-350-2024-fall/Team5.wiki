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

## How stakeholders can use the documentation
TODO

[SAD Home Page](https://github.com/SENG-350-2024-fall/Team5/wiki/Team5-SAD)