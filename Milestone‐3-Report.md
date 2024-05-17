# Milestone 2 Report

## 1. Executive Summary
### 1.1 Summary of project and current status
#### 1.1.1 Summary

#### 1.1.2 Status

### 1.2 Basic Functionality


### 1.3 URLs

| Deliverable | Status |
| -------- | ------- |
| [Github Repository]() | Completed ✔️|
| [Release Tag]() | Completed ✔️|
| [Deployed Application]() | Completed ✔️|
| [APK for Mobile Application]() | Completed ✔️|
| [API Documentation]() | Completed ✔️|
| [Requirements]() | Completed ✔️|
| [Class Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Class-Diagram) | Completed ✔️ |
| [Use Case Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Use-Case-Diagram) | Completed ✔️|
| [Sequence Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Sequence-Diagram) | Completed ✔️|
| [Activity Diagrams](https://github.com/bounswe/bounswe2024group1/wiki/Activitiy-Diagrams) | Completed ✔️|
| [Project Plan]() | Completed ✔️|
| [Responsibility Assignment Matrix](https://github.com/bounswe/bounswe2024group1/wiki/Responsibility-Assignment-Matrix) | Completed ✔️ |

### 1.3 Instructions to Build & Deploy 


### 1.4 Information to Test the Application
One can create an account with their desired email address and password to sign up and test our application in any way they like.


### 1.5 Challenges, Strategies and Reflections

### 1.5.1. Frontend

For the frontend, we've decided to use Vite for its speed and excellent developer server. We bootstrapped the project using `create-vite` with the `react-ts` preset and started configuration from there.

- We've decided to set up ESLint and Prettier to ensure code quality and consistency.
- We've added Husky to ensure that the codebase is linted and tested before being committed.
- **The Boilerplate**: We've decided to use `shadcn-ui` for the UI components and TailwindCSS for styling. We've also added React Router for routing. As `shadcn-ui` is a custom UI library, we've also added the necessary types for TypeScript.
- For the production setup, we've decided to go with the battle-tested Nginx web server. We have a classical SPA setup where the frontend is served by Nginx.
- For tests, we've decided to use `vitest` which relies on `vite` as its backend. This enabled us to have tests run in the same build environment as all the other versions of the application.


Some of the challenges for the frontend were deciding how to write tests. The frontend is hard to test, as its contract is to the user and not explicitly defined. Since our Requirements have no specific UI requirements, testing the UI is done by carefully deciding the contracts of the components and the best ways to test them.

For this, we've decided to go with basic interaction with the UI and observing the effects on global state and the UI again. This created the most reliable and relevant testing environment for our current frontend development process.

#### 1.5.2. Mobile
- _**Choosing a mobile framework:**_ We chose expo as a mobile framework for our mobile project as it's easy to intialize and configure. Plus it does not require the installation of a mobile device emulator which can be a very tedious proccess.
- _**Choosing a css framework:**_ Next challenge was to choose a good css framework. Eventually we decided on tailwind because of it's ease of use.
- _**Typescript or Javascript:**_ We were conflicted between using javascript or typescript for the mobile project. We ended up using typescript because it has a type system.
#### 1.5.3. Devops


The software development lifecycle of a project has a big impact on the efficiency of engineers. Code reviews are a powerful tool for building a shared understanding of the codebase and ensuring that the codebase is of high quality. This is why we've created a [Contribution Guide](https://github.com/bounswe/bounswe2024group1/wiki/Contribution-Guide) that explains in detail how contributions will be reviewed and merged into the project.

We believe that any time put into DevOps is time well spent in the long run. In this milestone, We've aimed to achieve a multitude of goals in the DevOps domain.

To ensure that developers have the resources to develop efficiently and deploy confidently, a locally reproducible production environment and an easy-to-set-up development environment is paramount. In addition, a well-documented deployment workflow and preferably a CI/CD pipeline reduces the room for mistakes and allows developers to focus on code. It is also generally preferred that infrastructure is declared as code, both to serve as documentation and to allow a project to easily scale/replicate.

We believe that we've achieved most of these goals in this milestone.

We've created a production-like compose setup with an nginx server that serves the frontend static files and reverse-proxies the `/api` path to the backend server. The backend is compiled into a `jar` file and served by a `java` container. The frontend is compiled into static files and served by an `nginx` container.

We've created a development compose setup with the frontend's `vite` dev server which reverse-proxies `/api` to the backend container. The backend uses a `maven` image to install dependencies and serve a development server (which updates on recompile). The frontend's development server has hot reloading enabled which enables fast iteration.

We've declaratively created our infrastructure for staging and production. We've ensured reproducibility by using docker images for all environments.

Some of the challenges were finding the best practices in the ever-changing landscape of software engineering. There are many articles with old tooling and configuration that is no longer best practice. We've had to sift through these to find the best practices for our project.

#### 1.5.4. Backend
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




## 2. Contributions
### 2.1 Mehmet Efe Akça

### 2.2. Ufuk Altunbulak

### 2.3. Nazire Ata

### 2.4. Enes Başer

### 2.5. Çağatay Çolak

### 2.6. Aslı Gök

### 2.7. Boray Kasap

### 2.8. Yiğit Memceroktay

### 2.9. Yüksel Eren Şen

### 2.10. Atakan Yaşar






