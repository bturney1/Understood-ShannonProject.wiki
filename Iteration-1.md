# Shannon Apple Watch Monitoring
## 1. Team info: Team Understood
   * Benjamin Turney
   * Ethan Clark
   * Victor Savala
   * Luis Ocada
## 2. Vision Statement:
A program that grabs patient vitals from an Apple Watch for Shannon Health. The program will present this data to health
professionals as well as analyze the data to predict trends in patient's vitals. It will also give the health professionals
customizable alerts for when vitals breach certain thresholds.
## 3. Feature List:
* Monitor and visualize patient vitals.
* Analyze data to determine trends in the patient's vitals.
* Alert patient and healthcare providers of abnormal readings.
* Possibility of integration with Shannon's EHR
## 4. UML Use Case Diagram:
![](https://cdn.discordapp.com/attachments/1152687083253678209/1155688754376351795/Use_Case.png)
## 5. UI Sketches:

#### Patient app view:
![Patient Side Example drawio (2)](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/0f36d7bb-be68-4d7a-8fe3-18d36a762f83)
***

#### Health professional login:
![Provider Side drawio](https://github.com/bturney1/Understood-ShannonProject/assets/76751643/aeb2d88e-5590-43da-8084-b7336790c042)
***

## 6. Key use-cases:
#### Patient login:

***

#### Health professional login:

***

#### Displaying data:

***

## 7. Architecture:
* **HealthKit API** will be used to pull from the phone's vitals database.
* **CoreMotion** Will be used for realtime data updates.
* **CloudKit JS** Will be used to store data outside of the patient's devices and provide access to the healthcare providers.