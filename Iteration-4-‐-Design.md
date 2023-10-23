# 1. Introduction
### Purpose of the system
This project is for Shannon, a medical center that serves all of San Angelo, Texas. Shannon would like to better their monitoring of patients with the use of Apple Watches. So they reached out to us to create a system that tracks the patient's vitals through the Apple Watch and then analyze and display them to health professionals.
### Design goals
### Definitions, acronyms, and abbreviations
### References
HealthKit documentation - https://developer.apple.com/documentation/healthkit      
SwiftUI documentation - https://developer.apple.com/documentation/swiftui     
Firebase documentation - https://firebase.google.com/docs/reference/js     
### Overview
This system will grab the patient's vitals from Apple's HealthKit. These vitals will be sent to a database and displayed for the patient to view on their personal phone. Then the health professional will have a website to access patient's vitals. The website will present a dashboard which will give notifications and alerts for vitals that are concerning. Then from the dashboard the professional can search for a specific patient or view the patient that gave the notification or alert. The search will be alphabetically sorted, and will give the list of patients that use the monitoring app. Clicking on a patient would give the patient profile, that will display all their vitals and give some analyzation for trends or warning.
# 2. Proposed software architecture
### Overview
### Subsystem decomposition
![PackageDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/a5aab72f-a23a-4c90-80c6-728e00658c38)
### Hardware/software mapping
A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
### Persistent data management
A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
### Access control and security
Access matrix, which users access which parts of the software.
### Global software control
From the patient app, it would request login information when the patient logs in to verify login information. It would then send data to the database when the patient first logs into the app and periodically, about every 20 minutes, as long as the app is running or in the background. The patient data would not be sent when the app is suspended. Then from the professional website, it would request login information when the professional logs into the webpage to verify login information. It would request patient data when their is a refresh of the page or accessing different page.
### Boundary conditions
List and describe the boundary conditions: startup, shutdown, and error behavior of the system.
# 3. Subsystem services
UML Class Diagram for each subsystem in 3.ii
# Glossary
# Appendix. Project Plan
Project tasks (product backlog) and time needed to implement with a deadline.
