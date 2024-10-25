# Customer Milestone 1 Report

<!-- Add a brief introduction about the milestone and its goals -->
This milestone was focused on design, documentation and frontend/mobile development. We prioritized these to make sure we can show a demo with the most significant features. This allowed us to get feedback from the customer and to set the right direction for the project.

## Project Status
<!-- Summarize the current state of the project. Include:
- What has been accomplished
- What is currently in progress
- Major challenges encountered
- Any deviations from original plan -->
We mainly focused on the documentation deliverables for this milestone, as well as the backend, mobile and frontend. We decided on what to show on our Customer Milestone presentation and focused on developing the features that we wanted to display.

In backend development, we implemented user management endpoints (GET, POST, PUT, DELETE for followers/following, Sign-up, Sign-in, and self-following) and introduced security filters for JWT-based authentication. Additionally, we worked on continuous deployment setup, fixed CI for the backend, and ensured authorization for all GET requests. On the frontend, we implemented components including the Profile Page, Question and Answer Cards, and Tag Search functionalities, alongside implementing the initial mobile components for the Answer, Question, and Tag views.

The documentation and DevOps teams also created our project structure by editing last year's requirements for this year’s specific needs. We also worked hard to create the Design Diagrams, in the light of the feedback we received for last year’s diagrams. We prepared use case, sequence, and activity diagrams, as well as detailing system, functional, and non-functional requirements. Additionally, the team organized the sidebar structure for CMPE451 documentation and set up templates for team-specific document workflows.

### Planned Changes
<!-- Detail any changes planned for the next phase based on:
- Technical requirements
- Customer feedback
- Team capacity
- Lessons learned -->
Based on our customer feedback and team discussions, we plan to make the following changes in our next development phase:

1. **Tag System Refinement**
   - Develop clear policies for tag creation and management
   - Integrate Wikidata for programming language and framework tags
   - Establish guidelines for user-created tags vs. system tags

2. **Question Classification System**
   - Implement difficulty levels (Beginner, Medium, Hard)
   - Add categorization by computational concepts
   - Create a structured taxonomy for question types

3. **Development Process Improvements**
   - Adopt a more iterative approach with regular customer feedback
   - Create and review mockups before implementation
   - Schedule regular customer check-ins for feature validation

4. **Technical Enhancements**
   - Prioritize implementation of computational elements
   - Develop framework for code execution and testing
   - Enhance tag-based search and filtering capabilities

5. **Documentation and UI Updates**
   - Clarify optional vs. required fields in registration
   - Improve user guidance for tag usage
   - Consider adding library-specific documentation sections

These changes will be prioritized based on technical dependencies and team capacity, with implementation beginning in the next sprint cycle.


## Customer Feedback and Reflections
<!-- Add the main points from the customer demo:
- What features were well-received
- What improvements were suggested
- Any clarifications provided
- How this feedback will be incorporated -->

During the customer demo, we received valuable feedback and questions about various aspects of our system:

1. **Registration Location Field**
   - Question: Why is location asked during registration?
   - Clarification: We explained that location is an optional field during registration

2. **Programming Language Focus**
   - Question: When will programming language specific elements be implemented?
   - Response: We explained our plans to:
     - Implement filtering by frameworks and programming languages
     - Connect questions to tags fetched from Wikidata
     - Support computational elements in the system
   - Customer emphasized the importance of supporting computational elements

3. **Tag System Implementation**
   - Question: Will users be able to create their own tags?
   - This sparked an important discussion about tag management
   - Customer suggested avoiding a fully user-community based approach like Stack Overflow
   - Need to establish clear guidelines for tag creation and management

4. **Development Process Suggestion**
   - Recommendation to create mockups and schedule customer appointments before deep implementation
   - This will help align development with customer expectations early on

5. **Question Categorization**
   - Suggestion to implement difficulty levels (Beginner, Medium, Hard)
   - Additional suggestion to categorize by computational concepts (recursion, dynamic programming, etc.)
   - Team agreed this would be valuable addition

6. **Library Documentation**
   - Question about including sub-forums for libraries
   - This remains under consideration for future development

The feedback highlighted several key areas for improvement and clarification in our requirements and implementation plans. The team particularly noted the importance of:
- Establishing clear tag management policies
- Implementing question difficulty levels
- Supporting computational elements more explicitly
- Following a more iterative development process with regular customer feedback
### **Suggested Improvements**

Based on customer feedback, we have identified several key improvements to be implemented:

1. **Tag System Specifications**
   - Evaluate and define tag creation policies:
     - Consider hybrid approach combining Wikidata tags and user-created tags
     - Establish clear guidelines for tag management and moderation
     - Define validation process for user-submitted tags

2. **Question Difficulty Classification**
   - Implement a three-tier difficulty system:
     - Beginner level for fundamental concepts
     - Medium level for intermediate challenges
     - Hard level for advanced problems
   - Add clear criteria for each difficulty level
   - Allow question authors to set appropriate difficulty tags

3. **Library Documentation Support**
   - Expand tag system to include software libraries and frameworks
   - Consider dedicated sections for popular libraries
   - Enable filtering questions by library/framework tags

These improvements will be prioritized and discussed in detail during the next team meeting to create concrete implementation plans.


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
Our [README](https://github.com/bounswe/bounswe2024group1/blob/main/README.md) contains the information about the project structure, deployment instructions, and other relevant information.

Each subdirectory (frontend/mobile/backend) has its own README file that contains information about the directory structure, deployment instructions, and other relevant information. These can be accessed via [backend](https://github.com/bounswe/bounswe2024group1/blob/main/backend/README.md), [frontend](https://github.com/bounswe/bounswe2024group1/blob/main/frontend/README.md), and [mobile](https://github.com/bounswe/bounswe2024group1/blob/main/mobile/README.md).

Our CI runs can be accessed via [Actions](https://github.com/bounswe/bounswe2024group1/actions).

The deployment can be accessed [here](https://programming-languages-forum-ahwzj.ondigitalocean.app/)

#### Software Design Diagrams
- [Sequence Diagram](https://github.com/bounswe/bounswe2024group1/wiki/Sequence-Diagram)
- [Use Case Diagram](https://github.com/bounswe/bounswe2024group1/wiki/Use-Case-Diagram)
- [Activity Diagram](https://github.com/bounswe/bounswe2024group1/wiki/Activity-Diagram)
- [Class Diagram](https://drive.google.com/file/d/1zA3Jx5Lm9HvZ41KHNUTcYI22U8Qi0IIE/view?usp=sharing)

## Project Plan Evaluation
<!-- Evaluate how well the team followed the project plan:
- What went according to plan
- What needed to be adjusted
- Impact of any changes
- Lessons learned for future planning -->
### What Went According to Plan
- The team successfully followed the planned development phases, starting with requirements gathering and moving through design, implementation, and testing.
- The division of work between frontend, backend, and mobile teams was executed effectively.
- Most planned features for this milestone were completed on time.
- Code reviews were conducted regularly with knowledge sharing.

### What Needed Adjustment
- Initial timeline estimates for some complex features like code snippets and tag integration needed to be extended.
- We had to adjust our approach to mobile development, opting to reuse frontend code where possible to improve efficiency.
- The deployment process required more time than initially planned due to configuration challenges.

### Impact of Changes
- The decision to reuse frontend code in mobile development accelerated our mobile app development significantly.
- Extended timelines for complex features resulted in higher quality implementations but pushed some lower-priority features to future milestones.
- Additional time spent on the continuous deployment setup will benefit future deployments through the simplified deployment process.

### Lessons Learned
- More buffer time should be allocated for complex features and deployment tasks in future planning.
- Early setup of development environments and CI/CD pipelines is crucial for smooth project progression.
- Regular code reviews and pair programming sessions help maintain code quality and knowledge sharing.
- Better estimation of task complexity is needed for more accurate timeline planning.


## Tools and Process Evaluation
<!-- Evaluate the effectiveness of:
- Development tools
- Communication tools
- Project management approach
- CI/CD pipeline
- Testing strategies -->

### Development Tools
- **IDEs and Code Editors**: Visual Studio Code proved highly effective for development across all platforms. Its extensions and debugging capabilities significantly improved productivity.
- **Git and GitHub**: Version control and collaboration worked smoothly. GitHub's project management features, including issues and pull requests, were instrumental in organizing work.
- **Docker**: Containerization helped maintain consistency across development environments and simplified deployment.
- **Github Actions**: Automated testing and deployment workflows have been implemented successfully.

### Communication Tools
- **Whatsapp**: Served as our primary communication platform. The ability to hold polls was used effectively.

### Project Management Approach
- **GitHub Projects**: Used for task tracking and sprint planning. The Kanban board visualization helped identify bottlenecks.
- **Code Review Process**: Mandatory reviews for all PRs ensured code quality and knowledge sharing.

### CI/CD Pipeline
- **GitHub Actions**: Automated testing and deployment workflows significantly reduced manual effort.
- **Deployment Strategy**: Continuous deployment to DigitalOcean worked well after initial setup challenges.
- **Areas for Improvement**: Need to add more automated tests and implement staging environments.

### Testing Strategies
- **Unit Testing**: Implemented for backend services and frontend components using Vitest.
- **Manual Testing**: Comprehensive testing of UI flows and mobile features.
- **Future Improvements**: Need to increase test coverage and implement end-to-end testing.


## Individual Contributions

### Mehmet Efe Akça
#### Responsibilities
I was responsible for the frontend, mobile and devops. I coordinated the deployments to production and mobile builds. I also coordinated the milestone report effort.


#### Main Contributions


In terms of design, I contributed to the requirements tasks majorly. I and Nazire utilized last year's requirements to create a starting point for this year's requirements. Then, we split the rest of the work into issues and assigned them to the team. We also took on a couple of these issues to speed up the process.

On the frontend, I set up the repo with best practices, by updating to latest packages and adding linting. I implemented the question page, answer view, tag search, code snippets, login/signup, and search page.

On the mobile side, I set up the mobile repo with best practices, with gluestack-ui components and Nativewind (This allowed us to speed up by reusing frontend code). I implemented the tag page, answer view, question view, and profile page by reusing frontend code.

On the devops side, I set up the DigitalOcean environment and configured the CI/CD pipeline. I also contributed to speeding up the backend tests by suppressing logs (which were overhead).

#### Code-related significant issues
* Customer Milestone Report 1 [#433](https://github.com/bounswe/bounswe2024group1/issues/433)
* [DevOps] Deploy to DigitalOcean [#370](https://github.com/bounswe/bounswe2024group1/issues/370)
* [DevOps] Set up Local Development [#355](https://github.com/bounswe/bounswe2024group1/issues/355)
* Set up Frontend [#353](https://github.com/bounswe/bounswe2024group1/issues/353)
* [Frontend] Implement Code Snippets [#371](https://github.com/bounswe/bounswe2024group1/issues/371)
* [Frontend] Implement Question Card [#369](https://github.com/bounswe/bounswe2024group1/issues/369)
* [Frontend] Implement Answer Card [#368](https://github.com/bounswe/bounswe2024group1/issues/368)
* [Frontend] Implement Tag Search [#367](https://github.com/bounswe/bounswe2024group1/issues/367)
* [Frontend] Implement Answer View [#365](https://github.com/bounswe/bounswe2024group1/issues/365)
* [Frontend] Implement Question Page (w/o answer) [#363](https://github.com/bounswe/bounswe2024group1/issues/363)
* [Frontend] Implement Login/Signup Flow [#359](https://github.com/bounswe/bounswe2024group1/issues/359)
* [Mobile] Implement Tag Page [#423](https://github.com/bounswe/bounswe2024group1/issues/423)
* [Mobile] Implement Answer View [#422](https://github.com/bounswe/bounswe2024group1/issues/422)
* [Mobile] Implement Question View [#421](https://github.com/bounswe/bounswe2024group1/issues/421)
* [Mobile] Implement Profile [#420](https://github.com/bounswe/bounswe2024group1/issues/420)
* Initialize mobile [#378](https://github.com/bounswe/bounswe2024group1/issues/378)
* Implement Continuous Deployment [#375](https://github.com/bounswe/bounswe2024group1/issues/375)

#### Non-code related significant issues
* Frontend Requirements and User Interface Guidelines [#342](https://github.com/bounswe/bounswe2024group1/issues/342) (Documentation)
* Non-Functional Requirements: Performance, Security, and Accessibility [#341](https://github.com/bounswe/bounswe2024group1/issues/341) (Documentation)
* System Requirements: Wikidata Integration [#339](https://github.com/bounswe/bounswe2024group1/issues/339) (Documentation)
* Choose a standard for the project [#335](https://github.com/bounswe/bounswe2024group1/issues/335) (Chore)
* Create Class Diagrams [#352](https://github.com/bounswe/bounswe2024group1/issues/352) (Medium Priority Documentation)
* API Schema [#348](https://github.com/bounswe/bounswe2024group1/issues/348) (Backend Documentation)
* Change search UI design to dropdown [#366](https://github.com/bounswe/bounswe2024group1/issues/366) (Medium Priority Design)

### Merged PRs
- [[Release] Pre-release](https://github.com/bounswe/bounswe2024group1/pull/432)
- [[DevOps] Test PR Validation](https://github.com/bounswe/bounswe2024group1/pull/427)
- [[Devops] Shortened Backend Tests CI output](https://github.com/bounswe/bounswe2024group1/pull/426)
- [[Release] Do another test release](https://github.com/bounswe/bounswe2024group1/pull/424)
- [[Release] Do a test deploy](https://github.com/bounswe/bounswe2024group1/pull/416)
- [hot fix](https://github.com/bounswe/bounswe2024group1/pull/415)
- [[Mobile] Search Page](https://github.com/bounswe/bounswe2024group1/pull/413)
- [[Mobile] Login/Signup](https://github.com/bounswe/bounswe2024group1/pull/411)
- [[FE] Implement Tag Search](https://github.com/bounswe/bounswe2024group1/pull/409)
- [[FE] Implement Code Snippets](https://github.com/bounswe/bounswe2024group1/pull/406)
- [[FE] Implement Answer View](https://github.com/bounswe/bounswe2024group1/pull/403)
- [[FE] Create Question Page](https://github.com/bounswe/bounswe2024group1/pull/394)
- [Continuous Deployment for Mobile](https://github.com/bounswe/bounswe2024group1/pull/382)
- [Initialize mobile with best practices](https://github.com/bounswe/bounswe2024group1/pull/379)
- [Create API schema and update frontend API code](https://github.com/bounswe/bounswe2024group1/pull/377)
- [Implement continuous deployment](https://github.com/bounswe/bounswe2024group1/pull/374)
- [Create Answer & Question Card](https://github.com/bounswe/bounswe2024group1/pull/372)
- [Test Release](https://github.com/bounswe/bounswe2024group1/pull/358)
- [Setup local dev environment](https://github.com/bounswe/bounswe2024group1/pull/356)
- [feat: create frontend with updated packages](https://github.com/bounswe/bounswe2024group1/pull/354)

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

