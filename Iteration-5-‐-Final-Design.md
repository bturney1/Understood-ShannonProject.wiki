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
![PackageDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/8f74fe5a-5b2c-47a5-9d65-ca6794c8c374)
### Hardware/software mapping
![DeploymentDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/63514689/3641fb90-97cf-420e-b55b-905f40d7eded)
### Persistent data management
noSQL Data base model.
![Database Model noSQL drawio (1)](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/159e304d-a9e7-4512-a195-b319bffb5178)
### Access control and security   
![AccessMatrix](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/ba20a7fe-2637-4634-a47b-bc114f3b48e3)
### Global software control
From the patient app, it would request login information when the patient logs in to verify login information. It would then send data to the database when the patient first logs into the app and periodically, about every 20 minutes, as long as the app is running or in the background. The patient data would not be sent when the app is suspended. Then from the professional website, it would request login information when the professional logs into the webpage to verify login information. It would request patient data when there is a refresh of the page and when accessing a new page.
### Boundary conditions
iOS app
* Startup: Establish connection with firebase and send a backlog of data from before the app was started.
* Shutdown (close): No special behavior needed.
* Error - Connection cannot be established: data remains in HealthKit's HealthStore, so the app can send the backlog when the connection is reestablished.       

Database:     
* Startup: No action needed.
* Shutdown: Firebase should experience near 0 downtime. No action should be taken on shutdown because all shutdowns should be unexpected.
* Error - data or user unrecognized: either request re-send of data or blacklist that client if it is deemed malicious.     

Healthcare Interface:
* Startup: Sign in with user, fetch new patient data
* Shutdown: No action needed.
* Error - unrecognized data: request a refresh.
# 3. Subsystem services
Professional website:   
![ProfessionalWebsiteClassSystem](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/d1702a29-3a7e-4fd6-ac0d-be599af6b37a)   
Patient app:   
![PatientAppClassSystem](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/a491eec0-8676-438c-92b0-74decdbc5336)   
# 4. Implementation
The structure of the code is that each folder has a sub system, except the database. The folder titled, PatientApp, has the XCode project file in it
this can be put into XCode. There are two main files with all the written code, LoginView and ContentView, these are both swift files. These folders and
files were produced by Benjamin Turney and Victor Savala. Then the folder titled, ProfessionalWebpage, has the HTML, CSS, and JavaScript that went into building the website. All the HTML's are in the main ProfessionalWebpage folder, while the CSS and JavaScript are in the CSS and Scripts folders. These folders and files were produced by Benjamin Turney and Ethan Clark.
# Glossary
Firebase - A suite of cloud computing services available from Google. For this project, Firebase is the platform hosting the database and webserver.      
HealthKit - An API provided by Apple used to access health information from iOS devices.     
HealthStore - A type of object in the HealthKit framework which allows us to manage health data.
SwiftUI - A framework provided by Apple to help programmers write user interfaces for Apple devices in the swift programming language.     
# Appendix. Project Plan
Some project tasks on our timeline.
![image](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/c37292d5-42d8-46bf-bf73-f3067ef56e08)
