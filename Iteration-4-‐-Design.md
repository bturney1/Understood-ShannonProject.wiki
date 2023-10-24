# 1. Introduction
### Purpose of the system
This project is for Shannon, a medical center that serves all of San Angelo, Texas. Shannon would like to better their monitoring of patients with the use of Apple Watches. So they reached out to us to create a system that tracks the patient's vitals through the Apple Watch and then analyze and display them to health professionals.
### Design goals
A main design goal for these systems is to make it easy for the health professional to view and analyze data of their patients. This can be achieved by the design of the overall system being compact with its uses. The use of HealthKit is essential but also makes it easy to acquire the health data tracked by Apple Watches. Then with the use of SwiftUI we can make a UI for the patients to easily use the app and send their data.
### Definitions, acronyms, and abbreviations
* HealthKit - a framework API provided by Apple for health and fitness data on iPhone and Apple Watch.
* SwiftUI - a framework for Apple products that provides views, controls, and layouts for user interfaces
### References
HealthKit documentation - https://developer.apple.com/documentation/healthkit      
SwiftUI documentation - https://developer.apple.com/documentation/swiftui        
### Overview
This system will grab the patient's vitals from Apple's HealthKit. These vitals will be sent to a database and displayed for the patient to view on their personal phone. Then the health professional will have a website to access patient's vitals. The website will present a dashboard which will give notifications and alerts for vitals that are concerning. Then from the dashboard the professional can search for a specific patient or view the patient that gave the notification or alert. The search will be alphabetically sorted, and will give the list of patients that use the monitoring app. Clicking on a patient would give the patient profile, that will display all their vitals and give some analyzation for trends or warning.
# 2. Proposed software architecture
### Overview
### Subsystem decomposition
![PackageDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/a5aab72f-a23a-4c90-80c6-728e00658c38)
### Hardware/software mapping
![DeploymentDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/63514689/0fc3e2d0-63d3-4b41-84ef-1acfb543dc17)
### Persistent data management
A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
### Access control and security
![AccessMatrix](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/ba20a7fe-2637-4634-a47b-bc114f3b48e3)

### Global software control
From the patient app, it would request login information when the patient logs in to verify login information. It would then send data to the database when the patient first logs into the app and periodically, about every 20 minutes, as long as the app is running or in the background. The patient data would not be sent when the app is suspended. Then from the professional website, it would request login information when the professional logs into the webpage to verify login information. It would request patient data when their is a refresh of the page or accessing different page.
### Boundary conditions
iOS app
* Startup: Establish connection with firebase and send a backlog of data from before the app was started.
* Shutdown (close): No special behavior needed.
* Error - Connection cannot be established: data remains in HealthKit's HealthStore, so the app can send the backlog when the connection is reestablished.       

Database:     
noSQL Data base model using collections and documents, each collection will have many documents.
![Database Model noSQL drawio](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/021c890c-2c42-4772-b0e5-e9e4754b29ed)

* Startup: No action needed.
* Shutdown: Firebase should experience near 0 downtime. No action should be taken on shutdown because all shutdowns should be unexpected.
* Error - data or user unrecognized: either request re-send of data or blacklist that client if it is deemed malicious.     

Healthcare Interface:
* Startup: Sign in with user, fetch new patient data
* Shutdown: No action needed.
* Error - unrecognized data: request a refresh.
# 3. Subsystem services
UML Class Diagram for each subsystem in 3.ii
# Glossary
# Appendix. Project Plan
Project tasks (product backlog) and time needed to implement with a deadline.
