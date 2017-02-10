# SDS - Software Design Specification
The SDS document is the guideline for the implementation of our product. <br/>This document will serve us during the process of implementing software solutions to the up-coming problems in this SW project.

## Document Goals
* To describe the software structure.
* To describe the software components
* To describe the relations between each component in our product.
* To set a proper infrastructure for the future development.
* To enlighten the flow of our software.
* To set an anchor for the correctness of our functional implementation.
* To serve as a basis for the future software testing

## Main Product Features

**1. <u>Create a geographical control application</u>**<br>
Create a control application that will supply a friendly and comfortable GUI that will arrange the requested detectioned data from all the G-scans guns available. The application will provide an efficient algorithms for generating real time alerts and data mining.

**2. <u>Connect to G-Scan guns via WiFi HotSpot</u>**<br>
Implementing the feature that will enable the option of turn on an HotSpot from the field controller, connecting all the G-Scan guns in the surrounding area, and get stored data from the gun when a detection occurred.

**3. <u>Materials Coupling Algorithm</u>**<br>
Implementing the feature that will pop a real time alert in the control application when few substances that might consider as "not dangerous" by themselves, but a combination of them might trigger an explosive, are moving freely in the same radius.

**4. <u>Narco-trafficking Algorithm</u>**<br>
Implementing the feature that will allow to cluster a specific substance (i.e. from the same manufacturer) on the map, by some behavioral patterns of the substance (Ramen graphs, accuracy of a detection, etc..).
Further more, the algorithm will use those patterns to pop an alert when a kind of substance detected.

## Use Case Diagrams

* **<u>System's big picture<U\>**
<p align="center">
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/Use%20Cases/Project's%20big%20picture.png)
<p\>

* **<u>Field unit use case<U\>**
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/3582b55efc3828ef5de9c2e024fbd8fbf01b2f23/Documents/Diagrams/Use%20Cases/Project's%20main%20UC.png)

## UML Diagrams

### **Deployment Diagram![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Deployment%20Diagrams/DeploymentDiagram.png)**

### **Structure:** Class Diagrams
* **<u>Control application class diagram</U>**
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Class%20Diagrams/ControlApplicationClassDiagram.png)

* **<u>Control application GUI - MVC & command design patterns</U>**
<br>Concrete example on map "model view control"
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Class%20Diagrams/GUI%20Events%20UML.png)

* **<u>Head Quarter Server</U>**
<br>The main server that will centralize all the data from the field units
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Class%20Diagrams/LdsServerClassDiagram.png)

* **<u>G-Scan Tiny Server</U>**
<br>The server on the G-Scan that will listen to GET requests and return the requested stored data from it's database
<p align="center">
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Class%20Diagrams/TinyServerClassDiagram.png)
<p\>

### **Behaviour:** Sequence Diagrams
* **<u>Control Application Loading process</U>**
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Sequence%20Diagrams/Control%20Application%20Load%20Sequence%20Diagram.png)

* **<u>Client - Server architecture</U>**
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/UML%20Diagrams/Sequence%20Diagrams/Client%20-%20Server%20Sequence%20Diagram.png)

### **Persistence:** ERD Diagram
<p align="center">
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/ERD%20Diagram/ERD.PNG)
![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Diagrams/ERD%20Diagram/ERD%20part%202.PNG)
<p\>

## Risk Management

|   | Risk | Severity (1-5) | Response if risk will be realized |
|---|------|----------------|-----------------------------------|
| 1 | Team member quits| 4 | We will have to move the assignments to the other team member while removing the less important features ahead|
| 2 | Wrong assessments about development schedule | 5 | We will reschedule our plan, update our list of features with a new priorities and will remove the less important features from our work plan |
| 3 | Client's requirements change | 4 | We will meet up with our client and will try to fulfill the customer's request with a minimum deviation from the original plan|
| 4 | Lack of cooperation from the client side | 2 | We will try to reconnect while developing and implementing the original requirements that the team members managed to understand|
| 5 | Field server reaches its limitation | 3 | We will Change the field server with another who will be stronger and faster |
| 6 | Assimilation of the final product fails | 4 | We will Find the last working commit and fix the causing failures |
| 7 | G-Scan hardware doesn't support wireless network (WiFi) | 3 | We will rapidly find another solution - Bluetooth for example |
| 8 | Interfacing with a software that doesn't supply an API | 2 | We will find another software that will fulfill our intentions and that supplies an API |
| 9 | Assigned budget is not enough to complete the project | 5 | We will demand an extra budget after a deep research and analyze process for the needs and costs required |
| 10 | Real time performance is not sufficient | 4 | We will re-evaluate the existing code and will consider a refractory. We will try to implement more efficient algorithms | 
| 11 | Data Security is not strong enough | 5 | We will try to find a stronger encryption algorithm or will contact an external company that apprenticed with data protection |


## Related Documentation
- [Proposal document](https://github.com/aryeko/CommandAndControlSystem-LDS/wiki/Proposal)
- [Diary Log](https://github.com/aryeko/CommandAndControlSystem-LDS/wiki/Diary-Log)