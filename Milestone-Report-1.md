# Customer Milestone 1 Report

<!-- Add a brief introduction about the milestone and its goals -->

## Project Status
<!-- Summarize the current state of the project. Include:
- What has been accomplished
- What is currently in progress
- Major challenges encountered
- Any deviations from original plan -->
We mainly focused on the documentation deliverables for this milestone, as well as the backend, and frontend. We decided on what to show on our Customer Milestone presentation and focused on developing the features that we wanted to display.
 
In backend development, we implemented user management endpoints (GET, POST, PUT, DELETE for followers/following, Sign-up, Sign-in, and self-following) and introduced security filters for JWT-based authentication. Additionally, we worked on continuous deployment setup, fixed CI for the backend, and ensured authorization for all GET requests. On the frontend, we implemented components including the Profile Page, Question and Answer Cards, and Tag Search functionalities, alongside implementing the initial mobile components for the Answer, Question, and Tag views.

The documentation and DevOps teams also created our project structure by editing last year's requirements for this year’s specific needs. We also worked hard to create the Design Diagrams, in the light of the feedback we received for last year’s diagrams. We prepared use case, sequence, and activity diagrams, as well as detailing system, functional, and non-functional requirements. Additionally, the team organized the sidebar structure for CMPE451 documentation and set up templates for team-specific document workflows. 

### Planned Changes
<!-- Detail any changes planned for the next phase based on:
- Technical requirements
- Customer feedback
- Team capacity
- Lessons learned -->

## Customer Feedback and Reflections
<!-- Add the main points from the customer demo:
- What features were well-received
- What improvements were suggested
- Any clarifications provided
- How this feedback will be incorporated -->
### **Suggested Improvements**

The improvements suggested by the customers will be discussed in the next team meeting and actions will be taken as soon as possible.
* Deciding on specifications about tags: Can users create their own tags? Or do we only use WikiData to fetch tags?
* Adding “levels” for questions: Beginner, Medium, Hard.
* Including tags for libraries


## List and Status of Deliverables
### **Frontend Features**
   - [:link: Figma UI Design #346](https://github.com/bounswe/bounswe2024group1/issues/346) 

   - [:link: Set Up Frontend #353](https://github.com/bounswe/bounswe2024group1/issues/353) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/354)

   - [:link: [Frontend] Implement Login/Signup Flow #359](https://github.com/bounswe/bounswe2024group1/issues/359) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/393)

   - [:link: [Frontend] Implement Tag Page #362](https://github.com/bounswe/bounswe2024group1/issues/362) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/419)

   - [:link: [Frontend] Implement Profile Page #364](https://github.com/bounswe/bounswe2024group1/issues/362) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/412)

   - [:link: [Frontend] Implement Answer View #365](https://github.com/bounswe/bounswe2024group1/issues/365) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/403)

   - [:link: [Frontend] Implement Tag Search #367](https://github.com/bounswe/bounswe2024group1/issues/367) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/409)

   - [:link: [Frontend] Implement Answer Card #368](https://github.com/bounswe/bounswe2024group1/issues/368) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/372)

   - [:link: [Frontend] Implement Question Card #369](https://github.com/bounswe/bounswe2024group1/issues/369) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/372)

   - [:link: [Frontend] Implement Code Snippets #371](https://github.com/bounswe/bounswe2024group1/issues/371) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/406)




### Requirements Addressed
The following requirements have been implemented in this milestone:
- [1.1.1 Registration](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#111-registration)
- [1.1.4. Sign In](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#114-sign-in)
- [1.1.3 Personal Information](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#113-personal-information)
- [1.2.1 Profile Page Basics](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#121-basics)
- [1.2.3. Profile Page Content Listing](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#123-content-listing)
- [1.3.2 Tag Search](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#132-tag-search)
- [1.5 Tag Page > Basics & Question Listing](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#151-basics)
- [1.6 Question Page > Interaction with Questions & Interaction with Answers & Content & Code Snippets](https://github.com/bounswe/bounswe2024group1/wiki/Requirements#16-question-page)

### Software Artifacts
<!-- List all deliverables and their status. Include:
- Repository organization
- Documentation
- Design documents
- Test coverage
- Deployment status -->

## Project Plan Evaluation
<!-- Evaluate how well the team followed the project plan:
- What went according to plan
- What needed to be adjusted
- Impact of any changes
- Lessons learned for future planning -->

## Tools and Process Evaluation
<!-- Evaluate the effectiveness of:
- Development tools
- Communication tools
- Project management approach
- CI/CD pipeline
- Testing strategies -->
## Individual Contributions

### Mehmet Efe Akça
#### Responsibilities
<!-- Describe main responsibilities within the team -->

#### Main Contributions
<!-- Overview of contributions to the project -->

#### Code-related significant issues
* [DevOps] Deploy to DigitalOcean (#370)
* [Frontend] Implement Question Card (#369)
* [Frontend] Implement Answer Card (#368)
* [Frontend] Implement Tag Search (#367)
* [Frontend] Implement Answer View (#365)
* [Frontend] Implement Question Page (w/o answer) (#363)
* [Mobile] Implement Tag Page (#423)
* [Mobile] Implement Answer View (#422)
* [Mobile] Implement Question View (#421)
* [Mobile] Implement Profile (#420)
* Initialize mobile (#378)

#### Non-code related significant issues
* Frontend Requirements and User Interface Guidelines (#342)
* Non-Functional Requirements: Performance, Security, and Accessibility (#341)
* System Requirements: Wikidata Integration (#339)
* Choose a standard for the project (#335)
* Create Class Diagrams (#352)
* API Schema (#348)
* Change search UI design to dropdown (#366)

### Aslı Gök
#### Responsibilities
<!-- Describe main responsibilities within the team -->
For this milestone, I was mainly responsible for UI design on Figma with Nazire, creating scenarios and mockups with Nazire and Tarık and I was in frontend development team.

#### Main Contributions
<!-- Overview of contributions to the project -->
I have designed UI and reviewed/fixed software design diagrams with Nazire, also created mockups for the scenarios by hand, implemented Tag page in frontend for the demo, taken notes regarding the customer feedback during the demo and shared with the team for future developments.

#### Code-related significant issues
* [Frontend] Implement Tag Page (#362)

#### Non-code related significant issues
* Milestone 1 Tracker (#361)
* Create Scenario and Mockups (#347)
* Figma UI Design (#346)
* Functional Requirements: Feed and Search (#338)
* Fix Sequence Diagrams (#430)
* Fix Use Case Diagrams (#429)

[Previous PR section remains the same]

### Atakan Yaşar
#### Responsibilities
Worked on backend, database and bugs.

#### Main Contributions
Created Class diagram, Backend CI and reviewed backend pull requests.

#### Code-related significant issues
- [:link: [Backend] Set Up Backend #357](https://github.com/bounswe/bounswe2024group1/issues/357)
- [:link: [Devops] Fix Backend CI #404](https://github.com/bounswe/bounswe2024group1/issues/404)
- [:link: [Backend] Implement users/{userId}/followers GET endpoint #408](https://github.com/bounswe/bounswe2024group1/issues/408)
- [:link: [Backend] Add SelfFollowing feature #425](https://github.com/bounswe/bounswe2024group1/issues/425)

#### Non-code related significant issues
- [:link: Create Class Diagrams #352](https://github.com/bounswe/bounswe2024group1/issues/352)

- Additional information: To contribute mobile project, tried to build the mobile project. But failed to build it even though tried to solve the problem for ~10 hours.
### Enes Başer
#### Responsibilities
Generally dealed with backend, database structure & security part of the web. Also being responsible for determining field names and and classes in Wikidata which we will be using. 

#### Main Contributions
Reviewed requirements,class diagrams to check if there is mismatch between our future plan. Mostly, contributed to implementing backend part & help other team members to solve some problems happened in backend.

#### Code-related significant issues
- Issues that resolved
	* [Implement Security Filters](https://github.com/bounswe/bounswe2024group1/issues/380)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/381)
	* [Custom JWT Filter Implementation](https://github.com/bounswe/bounswe2024group1/issues/383)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/384)
	* [Implement signin signup endpoints & services ](https://github.com/bounswe/bounswe2024group1/issues/385)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/390)
	* [Implement Response & Request DTOs for authentication](https://github.com/bounswe/bounswe2024group1/issues/386)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/388)
	* [Implement users/me endpoint](https://github.com/bounswe/bounswe2024group1/issues/391)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/392)
	* [Create Class Diagram](https://github.com/bounswe/bounswe2024group1/issues/352)
* There are also some other issues that I dealed with which did not demonstrated during demo.
* [:link:Whole commit history link for development for Milestone 1](https://github.com/bounswe/bounswe2024group1/commits/develop?author=EnesBaserr&since=2024-10-15&until=2024-10-25) 
- Issues that reviewed
	* [:link: Backend Add SelfFollowing feature ]( https://github.com/bounswe/bounswe2024group1/issues/425 )
	* [:link: Initialize code snippets](https://github.com/bounswe/bounswe2024group1/issues/371)
	* [:link: Implement Tag Search ](https://github.com/bounswe/bounswe2024group1/issues/367)
	* [:link: Implement Answer View l](https://github.com/bounswe/bounswe2024group1/issues/365)
	* [:link: Inıtıalize Question W/O Answer](https://github.com/bounswe/bounswe2024group1/issues/363)
#### Non-code related significant issues
* Reviewed requirements and helped to design class diagram.
- Pull requests that you have created, merged, and reviewed:
  - [ **All merged PR links** ](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+assignee%3AEnesBaserr+milestone%3A%22451+-+Customer+Milestone+1%22)
  - [:link: Implement Security Filters](https://github.com/bounswe/bounswe2024group1/pull/381)
  - [:link: Custom JWT Filter Implementation](https://github.com/bounswe/bounswe2024group1/pull/384)
  - [:link: Implement signin endpoint & service](https://github.com/bounswe/bounswe2024group1/pull/390)
  - [:link: Implement signup endpoint & service](https://github.com/bounswe/bounswe2024group1/pull/389)
  - [:link: Implement Response & Request DTOs for authentication](https://github.com/bounswe/bounswe2024group1/pull/388)
  - [:link: Implement users/me endpoint](https://github.com/bounswe/bounswe2024group1/pull/392)
  - [:link: Implement users/{userId} GET endpoint ](https://github.com/bounswe/bounswe2024group1/pull/399)
  - [:link: Implemented users/{userId} PUT endpoint](https://github.com/bounswe/bounswe2024group1/pull/400)
  - [:link: Implemented users/{userId}/follow POST endpoint ](https://github.com/bounswe/bounswe2024group1/pull/401)
  - [:link: Implemented users/{userId}/unfollow DELETE endpoint](https://github.com/bounswe/bounswe2024group1/pull/402)
  - [:link: All reviewed PR links](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+milestone%3A%22451+-+Customer+Milestone+1%22+reviewed-by%3A%40me)


- Additional information: Reserached about appropriate SPARQL Query to retrieve information from Wikidata which will be one of the most important and also challenging feature. Also handled  exceptions thrown by Security Filter ( not same level with Htpp Exceptions) was challenging. [Exception- 1](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/web/AuthenticationEntryPoint.html) [Exception-2](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/access/AccessDeniedException.html)

### Nazire Ata
- Responsibilities: Mainly responsible for the frontend, also led the design diagrams team.
- Main contributions: Updated last year’s requirements to fit this year’s project, implemented some of the pages that we decided to present, worked on most of the design diagrams.

- Code-related significant issues:
- Issues that resolved
	* [[Frontend] Implement Login/Signup Flow#359](https://github.com/bounswe/bounswe2024group1/issues/359)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/393)
   	* [[Frontend] Implement Profile Page #364](https://github.com/bounswe/bounswe2024group1/issues/364) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/412)

- Issues that reviewed
	* [[Frontend] Implement Tag Page #362](https://github.com/bounswe/bounswe2024group1/issues/362)
	* [[Frontend] Implement Answer Card #368](https://github.com/bounswe/bounswe2024group1/issues/368)
	* [[Frontend] Implement Quesion Card #369](https://github.com/bounswe/bounswe2024group1/issues/369)
	* [Customer Milestone Report 1 #433](https://github.com/bounswe/bounswe2024group1/issues/433)

- Non-code-related significant issues:
	* [Create Use Case Diagrams](https://github.com/bounswe/bounswe2024group1/issues/351)
	* [Create Activity Diagrams](https://github.com/bounswe/bounswe2024group1/issues/350)
	* [Create Sequence Diagrams](https://github.com/bounswe/bounswe2024group1/issues/349)
	* [Scope out Requirements work](https://github.com/bounswe/bounswe2024group1/issues/326)

- Pull requests that have been created, merged, and reviewed:
  - [ **All merged PR links** ](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+assignee%3ANazireAta+milestone%3A%22451+-+Customer+Milestone+1%22+)
  - [:link: Implement Profile Page](https://github.com/bounswe/bounswe2024group1/pull/393)
  - [:link: Implement Login/Signup Flow](https://github.com/bounswe/bounswe2024group1/pull/393)
---

### Çağatay Çolak
#### Responsibilities
<!-- Describe main responsibilities within the team -->
I mainly worked on the diagrams part of the project and helped Enes Başer with the backend by writing endpoints for our project.

#### Main Contributions
<!-- Overview of contributions to the project -->
My contributions to the project's first milestone include creating diagrams, researching concepts and documenting them, writing new endpoints, and editing things.

#### Code-related significant issues
* Implement GET users/{userId}/following (#417)

#### Non-code related significant issues
* Create Responsibility Assignment Matrix (RAM) (#435)
* Create Use Case Diagrams (#351)
* Create Activity Diagrams (#350)
* Create Sequence Diagram (#349)
* Functional Requirements: Posts and Interactions (#337)
* Research and Document W3C Standards (#344)
* Create 'Guidelines and Resources', 'Personal Pages', 'Document Templates' and 'Researches' pages for the new term and edit the sidebar to make it clear by removing the 352 related contents (#328, #329, #330, #331, #332, #343)

[Previous PR section remains the same]

### Tarık Can Özden
#### Responsibilities
<!-- Describe main responsibilities within the team -->
Worked on functional requirements, milestone scenarios and research.


#### Main Contributions
<!-- Overview of contributions to the project -->
Wrote milestone scenarios and functional requirements for personalized recommendation system.


#### Code-related significant issues
<!-- List significant code-related issues resolved -->

#### Non-code related significant issues
   - [:link: Personalized Recommendation System](https://github.com/bounswe/bounswe2024group1/issues/345)
   - [:link: Milestone Scenarios](https://github.com/bounswe/bounswe2024group1/issues/347)

#### Pull Requests


<!-- Add reviewed PRs if any -->

#### Additional Information
<!-- Add any additional contributions or notes -->
Researched personalized recommendation systems, document embedding techniques and encoder-only models like BERT for text similarities.

