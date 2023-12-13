## 1. Introduction
### Purpose of the system
This project is for Shannon, a medical center that serves all of San Angelo, Texas. Shannon would like to better their monitoring of patients with the use of Apple Watches. So they reached out to us to create a system that tracks the patient's vitals through the Apple Watch and then analyze and display them to health professionals.
### Scope of the system
The system will include 3 major parts: The mobile app, the database, and the web UI. The mobile app will be used by patients, and the web UI will be used by healthcare providers. The database will only be accessible to administrators, and should only serve as a backend.
The app will gather health data through Apple's HealthKit framework and push the data and results to the database. The webUI will retrieve patient health data from the database and allow for healthcare providers to read it.
### Objectives and success criteria of the project
 * Allow health professionals easy access of their patient's vitals.
 * Give health professionals warnings for their patients.
### Definitions, acronyms, and abbreviations
 * HealthKit - a framework API provided by Apple for health and fitness data on iPhone and Apple Watch.
 * Firebase - the base location to assist in cross platform app development
 * Firestore - an application within Firebase which is used for building a cloud database
### References
HealthKit documentation - https://developer.apple.com/documentation/healthkit     
Firebase documentation - https://firebase.google.com/docs/reference/js
### Overview
This system will grab the patient's vitals from Apple's HealthKit. These vitals will be sent to a database and displayed for the patient to view on their personal phone. Then the health professional will have a website to access patient's vitals. The website will present a dashboard which will give notifications and alerts for vitals that are concerning. Then from the dashboard the professional can search for a specific patient or view the patient that gave the notification or alert. The search will be alphabetically sorted, and will give the list of patients that use the monitoring app. Clicking on a patient would give the patient profile, that will display all their vitals and give the professional the ability to set notification thresholds for specific vitals. 
***

## 2. Current system
Currently, Shannon only tracks vitals that are taken in-office or through hospital provided equipment, not through a patient's devices.

***

## 3. Proposed system

### Overview
In our system, Shannon healthcare providers will have access to a larger range of vitals that have been collected through the patient's own devices. The hospital will not have to issue any hardware, and will have data spanning nearly 100% availability, provided the patient continues to wear their smart watch.

### Functional requirements:
Mobile app:
* Login as patient
* Read data from HealthKit
* Analyze data for trends
* Display this data to the patient in-app
* Send data to our database
* Allow patient to recover account information

Web UI:
* Login as healthcare professional
* View priority notifications about only their patients
* View a list of their patients
* Navigate to a specific patient to view their health data history
* Perform analysis of the patient's vitals
* Visualize the flow of the patient's vitals
* Allow professional to recover account information

### Non functional requirements:
#### Usability
The data we collect should have some way for Shannon to feed it into their electronic health records' system (Epic EHR).
#### Reliability
Health data should be collected into the mobile app even if for some reason the database is unreachable, and uploaded when the connection is restored.
#### Performance
Battery drain should be considered wherever applicable, to minimize burden on patient's day-to-day usage.
#### Supportability
This system will exclusively function on devices running iOS 15 and greater, and requires a source of health sensors such as an Apple watch that publishes data to the HealthKit health store.
#### Implementation
App can be distributed through the official iOS App Store.
#### Interface
The mobile app interface will be made with SwiftUI, and the web UI will be made in HTML, CSS, and JavaScript.
#### Packaging
We currently do not rely on any external dependencies for any part of this project. All sections (mobile app, database, and web UI) are self-contained. A private API will be used to securely send data between endpoints and the database.
#### Legal
Data will be secured securely, with read access being exclusively available to those who expressly need it because the patient is assigned to them.

### System models:
#### Scenarios:
Patient Mobile App:\
![Patient Scenario](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/07979d8d-0c92-4109-96bd-4ece8ee7aa47)\
Health Professional Web App:\
![HealthScenario](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/fc46f245-2360-43d6-ae30-39be25a1e959)

#### Dynamic model:
![Dynamic Model](https://github.com/bturney1/Understood-ShannonProject/assets/145424979/f407f63e-92b8-49cc-9965-b591bca1f1ea)

#### Use case model
![UseCaseDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/4da2fd7b-3394-40c0-add5-ddab1f55c8e7)

#### Object model
![Class Diagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/7fe29048-6b4e-4eb6-86d2-03feacafbca2)

#### User interface—navigational paths and screen mock-ups
Mobile App UI:       
![mobileUI drawio](https://github.com/bturney1/Understood-ShannonProject/assets/63514689/b5ef6f93-35b2-447f-9db3-346a11ea7165)

Web App UI: 
![Provider_Side drawio](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/e1f2ede7-a389-448b-a6c3-e773dd975f20)

### 4. Glossary
* HealthKit - a framework API provided by Apple for health and fitness data on iPhone and Apple Watch.
* Firebase - the base location to assist in cross platform app development
* Firestore - an application within Firebase which is used for building a cloud database
### 5. First Implementation
* Began working with Google Firestire Database on Firebase.
* Implemented Firebase API on a sample local website to test connection to the database. Utilized sample HTML and CSS for the website, and javascript to import source scripts for firebase-app.js (basic firebase usage), firebase-auth.js (not utilized yet, but for user authentication), and firebase-firestore.js (for the firestore database functions). The script.js runs a function as soon as the page is loaded, which outputs all the current test data in from the database to the console log in the browser. 
![image](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/bf1e7ed3-b8ae-4502-8f63-81f701e2df2b)
* Started with a sample input/output login screen using Swift. This is code is located in https://github.com/bturney1/Understood-ShannonProject/tree/main/Prototyping.


