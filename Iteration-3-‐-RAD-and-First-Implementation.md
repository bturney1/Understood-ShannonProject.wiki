## 1. Introduction
### Purpose of the system
This project is for Shannon, a medical center that serves all of San Angelo, Texas. Shannon would like to better their monitoring of patients with the use of Apple Watches. So they reached out to us to create a system that tracks the patient's vitals through the Apple Watch and then analyze and display them to health professionals.
### Scope of the system
The system will include 3 major parts: The mobile app, the database, and the web UI. The mobile app will be used by patients, and the web UI will be used by healthcare providers. The database will only be accessible to administrators, and should only serve as a backend.
The app will gather health data through Apple's HealthKit framework, analyze the data for trends, and push the data and results to the database. The webUI will retrieve patient health data and trends from the database and allow for healthcare providers to read it.
### Objectives and success criteria of the project
 * Allow health professionals easy access of patient vitals
 * Give health professionals trends and warnings for patients
### Definitions, acronyms, and abbreviations
 * HealthKit - a framework API provided by Apple for health and fitness data on iPhone and Apple Watch.
### References
HealthKit documentation - https://developer.apple.com/documentation/healthkit
### Overview
This system will grab the patient's vitals from Apple's HealthKit. These vitals will be sent to a database and displayed for the patient to view on their personal phone. Then the health professional will have a website to access patient's vitals. The website will present a dashboard which will give notifications and alerts for vitals that are concerning. Then from the dashboard the professional can search for a specific patient or view the patient that gave the notification or alert. The search will be alphabetically sorted, and will give the list of patients that use the monitoring app. Clicking on a patient would give the patient profile, that will display all their vitals and give some analyzation for trends or warning. 
## 2. Current system

### 3. Proposed system

### 4. Glossary