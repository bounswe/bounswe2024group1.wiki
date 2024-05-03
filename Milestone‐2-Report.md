# Milestone 2 Report

## 1. Executive Summary
### 1.1 Summary of project and current status
#### 1.1.1 Summary

The "Semantic Browse for Cuisines" project is designed to discover, share, bookmark, and comment on the recipes of the cuisines. In a world where the exploration of global cuisines plays a significant role in cultural exchange, our project stands as an inspiration for people who are seeking to expand their culinary knowledge and connections. Our project's goal is to create a user-friendly platform that not only makes it easier to find diverse recipes but also encourages a community of culinary enthusiasts excited to share their culinary experiences.

The core of our project is its innovative method of compiling and displaying recipes from all around the world, making it simple for users to sort through a wide variety of cuisines. Semantic web principles are incorporated into the platform to guarantee that users can find recipes that meet their nutritional requirements, culinary interests, and dietary preferences. This innovative method goes above and beyond simply sharing recipes; it allows users to add comments, ratings, and bookmark recipes which expands the collective knowledge base.

The main goal of "Semantic Browse for Cuisines" is to create a friendly informative, and enjoyable platform where people are able to interact together via their shared love of food and cooking, regardless of their location or cultural background.

#### 1.1.2 Status
In the current stage, we are in the implementation phase of the project lifecycle. Since the first customer milestone, the requirements specification has been updated according to the given feedback and the design phase in the project lifecycle completed by creating class, use case, sequence and activity diagrams. After the completion of these parts, we have focused on the implementation. The team has been divided into sub-teams for development as backend, frontend and mobile teams. Team members with knowledge in these subjects started coding whereas others started learning them. 

In the implementation phase, the web and mobile application with user authentication and authorization (including register, login/out) and search functionalities have been implemented, dockerized and deployed. The links for the released repository, the deployed application are available below in the deliverables list.

- Link to the Release Tag for the Application 🔗: https://github.com/bounswe/bounswe2024group1/releases/tag/Group1-Practice-App-Release-v0.1
- Link to the Deployed Application 🔗 : https://semantic-cuisine-wh4f2.ondigitalocean.app/

### 1.2 List the status of deliverables

| Deliverable | Status |
| -------- | ------- |
| [Github Repository](https://github.com/bounswe/bounswe2024group1/releases/tag/Group1-Practice-App-Release-v0.1) | Completed ✔️|
| [Deployed Application](https://semantic-cuisine-wh4f2.ondigitalocean.app/) | Completed ✔️|
| [Class Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Class-Diagram) | Completed ✔️ |
| [Use Case Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Use-Case-Diagram) | Completed ✔️|
| [Sequence Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Sequence-Diagram) | Completed ✔️|
| [Activity Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Activitiy-Diagrams) | Completed ✔️|
| [Project Plan](https://github.com/orgs/bounswe/projects/54/views/4) | Completed ✔️|
| [Responsibility Assignment Matrix](https://github.com/bounswe/bounswe2024group1/wiki/Responsibility-Assignment-Matrix) | Completed ✔️ |
| [Meeting Note 8](https://github.com/bounswe/bounswe2024group1/wiki/Meeting-Notes-8) | Completed ✔️|
| [Meeting Note 9](https://github.com/bounswe/bounswe2024group1/wiki/Meeting-Notes-9) | Completed ✔️|
| [Meeting Note 10](https://github.com/bounswe/bounswe2024group1/wiki/Meeting-Notes-10) | Completed  ✔️|
| [Meeting Note 11](https://github.com/bounswe/bounswe2024group1/wiki/Meeting-Notes-11) | Completed ✔️|
| [Backend Meeting Note 1](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-Note-%E2%80%90-25.04.2024) | Completed ✔️|
| [Backend Meeting Note 2](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Meeting-Note-2%E2%80%90-26.04.2024) | Completed ✔️|

### 1.3 Lessons Learned 



### 1.4 Challenges 
#### 1.4.1. Frontend
#### 1.4.2. Mobile
- _**Choosing a mobile framework:**_ We chose expo as a mobile framework for our mobile project as it's easy to intialize and configure. Plus it does not require the installation of a mobile device emulator which can be a very tedious proccess.
- _**Choosing a css framework:**_ Next challenge was to choose a good css framework. Eventually we decided on tailwind because of it's ease of use.
- _**Typescript or Javascript:**_ We were conflicted between using javascript or typescript for the mobile project. We ended up using typescript because it has a type system.
#### 1.4.3. Devops
We believe that any time put into DevOps is time well spent in the long run. In this milestone, We've aimed to achieve a multitude of goals in the DevOps domain.

To ensure that developers have the resources to develop efficiently and deploy confidently, a locally reproducible production environment and an easy-to-set-up development environment is paramount. In addition, a well-documented deployment workflow and preferably a CI/CD pipeline reduces the room for mistakes and allows developers to focus on code. It is also generally preferred that infrastructure is declared as code, both to serve as documentation and to allow a project to easily scale/replicate.

We believe that we've achieved most of these goals in this milestone.

Some of the challenges were finding the best practices in the ever-changing landscape of software engineering. There are many articles with old tooling and configuration that is no longer best practice. We've had to sift through these to find the best practices for our project.

#### 1.4.4. Backend
  - _**Choosing a framework:**_ We have chosen Spring Boot as a backend framework because of the fact that most of us prefered Spring Boot over django in poll.
  - _**Ease of setting up and building backend project:**_ For efficient development and test purposes, everyone in the group should have ability to handle the building and setting up development environment of backend project. So our project includes documentation in md format for [instructions of setting up and building project](https://github.com/bounswe/bounswe2024group1/blob/main/backend/README.md)
  - _**Determining the version of Java, Spring Boot :**_  As a backend team, we determined the versions as following:
     - Java 17 (More stable and reliable compared to newer ones)
     - Spring Boot 3.1.11 (Well documented and ease of implementation of Spring Security)
  - _**Periodic Wikidata SPARQL Query:**_  Backend team planned to fetch data with using Wikidata Query Service peridically and store these datas in database. So, this periodic data fetching mechanism handled with @Scheduled annotation in Spring Boot which also provides  options for time interval between process.
  - _**API Specification :**_  We have defined an [API Specification](https://app.swaggerhub.com/apis/MehmetEfeAkca/Semantic-Cuisine/1.0.2) to ensure consistency and clarity in the development of RESTful endpoints, enhancing communication and collaboration among team members.
  - _**Spring Boot Guide and Documentation:**_ General information and configuration documentation about Spring Boot has been prepared to explain the general concepts to team members who lack experience. [Documentation Link 🔗](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Roadmap-and-Resources)
#### 1.4.5. Diagrams
##### 1.4.5.1. Class Diagram
During designing class diagram, we must consider the future development and ensure consistency between diagrams and future backend code structure. So, it took a bit longer time because we reviewed requirements many times and set meetings for get feedback for designed class diagram and rearragned it according to these feedbacks.
##### 1.4.5.2. Use Case Diagram
The main challenge while creating the use case diagram was the looking at the project from the user's perspective. Switching from the system developer approach point of view to the user point of view was a little bit confusing for designing some parts of the diagram. Another challenge was assuring the consistency between the requirements and the diagram, we have made these two consistent via reviewing mechanism within the team.

##### 1.4.5.3. Sequence Diagram
##### 1.4.5.4. Activity Diagram



## 2. Contributions

### 2.1. Mehmet Efe Akça

### 2.2. Ufuk Altunbulak

### 2.3. Nazire Ata

For this milestone, I worked on [UI Design](https://github.com/bounswe/bounswe2024group1/issues/64#issuecomment-2079408936) with [Mehmet Efe](https://github.com/bounswe/bounswe2024group1/wiki/Mehmet-Efe-Ak%C3%A7a), I was responsible for creating the icons, profile pages, search page, and recipe creation page [#64](https://github.com/bounswe/bounswe2024group1/issues/64). I was not experienced in front-end development, I needed to do comprehensive research on JavaScript and React. The most challenging part was to get used to working with front-end but with the help and patience of my teammate Mehmet Efe, I managed to learn with a hands-on approach. I implemented the signup and login pages [#91](https://github.com/bounswe/bounswe2024group1/issues/91).

Other than these, I wrote most of the [Meeting Notes](https://github.com/bounswe/bounswe2024group1/wiki/Meeting-Notes) and wrote the template for [Milestone 2](https://github.com/bounswe/bounswe2024group1/wiki/Milestone%E2%80%902-Report), and also updated the [Requirements](https://github.com/bounswe/bounswe2024group1/wiki/Requirements) based on the feedback for Milestone 1 [#67](https://github.com/bounswe/bounswe2024group1/issues/67).

### 2.4. Enes Başer
* Led the backend team, determining the future development plan and code structure.
* Initialized the backend project and implemented configurations for Authentication and Authorization, including Spring Security and JWT configurations. Issue Link : [#74](https://github.com/bounswe/bounswe2024group1/issues/74) 
* Developed endpoints and services related to login and signup. 
* Implemented JUnit Tests for authentication and authorization. 
* Created the Search controller and Wikidata Service, enabling data searches through the Wikidata SPARQL Service. Issue Link : [#81](https://github.com/bounswe/bounswe2024group1/issues/81)
* Implemented Request, Response, and Entity models for the MVP. To manage data updates, implemented a scheduling mechanism for periodically retrieving and checking data from Wikidata for any changes or updates. 
* Alongside Mehmet Efe, prepared and added Docker configurations for both development and production environments. Issue Link : [#76](https://github.com/bounswe/bounswe2024group1/issues/76)
* Prepared README.md for setting up and building backend app. Issue Link : [#88](https://github.com/bounswe/bounswe2024group1/issues/88)
* Prepared [Backend Roadmap and Resources for Spring Boot](https://github.com/bounswe/bounswe2024group1/wiki/Backend-Roadmap-and-Resources) Issue Link : [#87](https://github.com/bounswe/bounswe2024group1/issues/87)
* Created the [class diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Class-Diagram) Issue Link : [#71](https://github.com/bounswe/bounswe2024group1/issues/71)
* Commit history for implementation tasks : [Commit history link 🔗 ](https://github.com/bounswe/bounswe2024group1/commits/develop?author=EnesBaserr)


### 2.5. Çağatay Çolak

### 2.6. Aslı Gök
* Created the [use case diagram](https://github.com/bounswe/bounswe2024group1/wiki/Use-Case-Diagram) and finalized according to the review feedback of Mehmet Efe.
Issue link : [#79](https://github.com/bounswe/bounswe2024group1/issues/79)
* Reviewed the UI Design prepared by Mehmet Efe and Nazire.
* Updated the Responsibility Assignment Matrix for the milestone.
Issue link : [#109](https://github.com/bounswe/bounswe2024group1/issues/109)
* Haven't involved in the code implementation yet, still in the learning phase.


### 2.7. Boray Kasap

### 2.8. Yiğit Memceroktay
* For milestone 2, I mainly worked with the mobile project. I was responsible for configuring expo and implementing the designs for the mobile pages and adding functionality to them.
* Initialized and configured the mobile project.
* Implemented the design for the Registration, Sign Up, Home and Search pages.
* Added functionality to the pages such as login, registartion and search.
* Created the activity diagrams for the project.
### 2.9. Yüksel Eren Şen

### 2.10. Atakan Yaşar
* As a part of the backend team, discussed about backend implementations, tried to solve bugs with Enes Başer.
* Contributed and reviewed class diagram.
* Arranged [Project Roadmap](https://github.com/orgs/bounswe/projects/54/views/4)
* Researched on Docker to build backend on local environment. 
* Set up [Github Action](https://github.com/bounswe/bounswe2024group1/tree/devops/feature/119-backend-github-actions) workflows to automate the build






