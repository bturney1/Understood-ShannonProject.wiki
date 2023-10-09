# Shannon Apple Watch Monitoring
## 1. Team info: Team Understood
   * Benjamin Turney
   * Ethan Clark
   * Victor Savala
   * Luis Ocada
## 2. Vision Statement:
An Apple Watch monitoring program that grabs patient vitals and displays it to health care professionals in Shannon Health. The program will record patient data into a database and analyze it to predict trends in a patient's vitals, which will all be displayed to Shannon health professionals in an easy to navigate user interface. Each patient will also have access to their own data and trends. The program will also have customizable alerts for when patient vitals reach certain thresholds, or when emergencies occur with patients, such as falls or vitals reaching critical values.

## 3. Feature List:
Improved list the features from the previous iteration. Identify key features of your project, the features or use-cases you plan on targeting first for implementation, and the "if time permits" features as extended features.
* Monitor and visualize patient vitals.
* Analyze data to determine trends in the patient's vitals.
* Alert patient and healthcare providers of abnormal readings and health events (such as falls).
* Possibility of integration with Shannon's EHR

## 4. UML Use Case Diagram:
![UseCaseDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/6df2c6b0-8c77-42c4-87be-2e7425f823fc)

## 5. Key use-cases:
* Patient app:
Allows the patient to login to the app. After login it will ensure that the information is being sent to the database. Then it
will allow the patient to view their vitals in one place.

* Health app:
The provider side will be a webpage where employees may log in to view a dashboard with notifications and a patient's list. The 
alerts/notifications will alert the provider with falls, irregular trends, or critical vitals. Then the patient's list will give 
a list of patient's that are assigned to certain provider's. This list will have a search option to make it easier to find specific 
patients. Each patient in the patient's list will give the specific patient vitals for the provider to view and observe. The specific
patient's vitals will also try to show trends in the patient's health.

* Displaying data:
The data used for display for both the patient's app and the health provider's app will be the same. The patient's app will have the
data displayed on the app. Then the health provider's app will display data through the dashboard and through the specific patient's
profiles.


## 6. Sequence Diagrams:
![UserAppSequenceDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/63727d27-816a-4684-bbe8-4ca66c18a77d)
![HealthAppSequenceDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/35ac21c0-b12d-4ae9-b097-8ca3d7e533b8)

## 7. Architecture: 
![ArchitectureDiagram](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/ef660081-830c-434e-a04d-d37c71d11c42)
* SwiftUI - mobile app UI, information gathered and sent to database
* CSS, Javascript - Healthcare provider interface, location to display database information
* HealthKit API - pulls patient vitals from the apple Health app
* CoreMotion - realtime motion data updates, helpful for detecting falls
* Firebase - Server for hosting database

## 8. UML Class diagram(s):
![image](https://github.com/bturney1/Understood-ShannonProject/assets/63514689/ac9beb47-25e4-4fc5-a21a-47dce39b2a71)

## 9. Initial code:
Some [initial code](https://github.com/bturney1/Understood-ShannonProject/tree/main/Prototyping).
## 10. Project Timeline:
![image](https://github.com/bturney1/Understood-ShannonProject/assets/128557678/82af98ff-ef36-49da-8331-30991171eaab)