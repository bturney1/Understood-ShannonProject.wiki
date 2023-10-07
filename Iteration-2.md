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
[Key use-cases explained as sequence diagrams (a few of them) to identify key components of the system.]

## 7. Architecture: Give your full technology stack as well as any other APIs/frameworks you plan on incorporating.

    Include an architecture overview diagram (UML subsystem diagram) and its explanation, so we can see you have a basic understanding of the components and how they will interact.
    Include a picture of how your stack will appear in deployment if it is not standard.
    Discuss which architectural design pattern(s) you are following in your design (if any, among MVC, layered, client-server, repository, pipe-filter, etc.).
    List all proposed frameworks and libraries you plan to use including web server, database, helper libraries such as JSON helper libraries, Google maps, Facebook API, etc.

## 8. UML Class diagram(s):

    The goal here is to make an initial crack at what the data structures and actions/methods will be for your application.
    You don't need the fanciest class diagrams but we do expect appropriate use of associations, including the multiplicity (0..n, 2, *, etc) and whole-part (diamond) annotations; use the proper arrow for inheritance; and, include fields not otherwise shown in the diagram as well as methods (no getters/setters, just meaty stuff) in the class box. Check this reference [design lecture notes](http://pl.cs.jhu.edu/oose/lectures/design.shtml#uml). Give examples and list the features of UML you need to use.
    The diagram(s) should be reasonably complete in that associations and actions (aka methods) alluded to in the use-cases/storyboards should be shown in the diagram.
    Keep the diagrams from becoming so big and the edges so tangled that it is not readable. An unreadable diagram is a useless diagram. For instance, don't include obvious stuff like getter/setter methods.
    Consider diagramming each package/component separately so there are many small diagrams instead of one large diagram.

## 9. Initial code:

    For this iteration the goals are to get everyone with a good development environment, getting familiar with the development stack you are using, and writing initial code.
    If you want to write some prototyping code to test some library or framework you are using, put it in a special spot in your Github repository, for example in a prototyping/ directory.
    You are required to have at least something there, including a hundred (or more) lines of original code. Please add a sentence or two to the wiki under this heading describing your initial implementation.
    All members of the group need to be able to have the dev stack stood up on their own development platform.
    Everyone will also need to make at least one commit to the GitHub repo for the group. If it is just a line in the readme so be it, but you need to have checked out the repo on your own computer and made the change there, don't just use the GitHub interface to edit.

## 10. Project Timeline:

    Make sure you have project backlog created in the Projects tab of your GitHub projects repo. Assign tasks to your team members.
    Make a project timeline using [GitHub Project Roadmap](https://github.com/github/roadmap/projects?query=is%3Aopen) to show your project's planning of activities, dependencies, and task assignments. Add a snapshot of it here. Make sure that all task deadlines finish by the end of the semester before project presentation.
    Include the current snapshot of your project timeline here and also provide a link to your project timeline (GitHub Project Roadmap)