## **Project Status**
---
### **Current Accomplishments**
We mainly focused on the documentation deliverables for this milestone, as well as the backend, and frontend. We decided on what to show on our Customer Milestone presentation and focused on developing the features that we wanted to display.
 
In backend development, we implemented user management endpoints (GET, POST, PUT, DELETE for followers/following, Sign-up, Sign-in, and self-following) and introduced security filters for JWT-based authentication. Additionally, we worked on continuous deployment setup, fixed CI for the backend, and ensured authorization for all GET requests. On the frontend, we implemented components including the Profile Page, Question and Answer Cards, and Tag Search functionalities, alongside implementing the initial mobile components for the Answer, Question, and Tag views.

The documentation and DevOps teams also created our project structure by editing last year's requirements for this year’s specific needs. We also worked hard to create the Design Diagrams, in the light of the feedback we received for last year’s diagrams. We prepared use case, sequence, and activity diagrams, as well as detailing system, functional, and non-functional requirements. Additionally, the team organized the sidebar structure for CMPE451 documentation and set up templates for team-specific document workflows. 

### **In-Prograss Work**







---
## **Customer Feedback**
---
### **Suggested Improvements**

The improvements suggested by the customers will be discussed in the next team meeting and actions will be taken as soon as possible.
* Deciding on specifications about tags: Can users create their own tags? Or do we only use WikiData to fetch tags?
* Adding “levels” for questions: Beginner, Medium, Hard.
* Including tags for libraries





---
## **Deliverables Status**
---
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




---

## **Individual Contributions**
---
### NAZIRE ATA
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


### ENES BAŞER
- Responsibilities: Generally dealed with backend, database structure & security part of the web. Also being responsible for determining field names and and classes in Wikidata which we will be using. 
- Main contributions: Reviewed requirements,class diagrams to check if there is mismatch between our future plan. Mostly, contributed to implementing backend part & help other team members to solve some problems happened in backend.
- Code-related significant issues:
- Issues that resolved
	* [Implement Security Filters](https://github.com/bounswe/bounswe2024group1/issues/380)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/381)
	* [Custom JWT Filter Implementation](https://github.com/bounswe/bounswe2024group1/issues/383)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/384)
	* [Implement signin signup endpoints & services ](https://github.com/bounswe/bounswe2024group1/issues/385)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/390)
	* [Implement Response & Request DTOs for authentication](https://github.com/bounswe/bounswe2024group1/issues/386)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/388)
	* [Implement users/me endpoint](https://github.com/bounswe/bounswe2024group1/issues/391)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/392)
	* [Create Class Diagram](https://github.com/bounswe/bounswe2024group1/issues/352)
* There are also some other issues that i dealed with which did not demonstrated during demo.
* [:link:Whole commit history link for development for Milestone 1](https://github.com/bounswe/bounswe2024group1/commits/develop?author=EnesBaserr&since=2024-10-15&until=2024-10-25) 
- Issues that reviewed
	* [:link: Backend Add SelfFollowing feature ]( https://github.com/bounswe/bounswe2024group1/issues/425 )
	* [:link: Initialize code snippets](https://github.com/bounswe/bounswe2024group1/issues/371)
	* [:link: Implement Tag Search ](https://github.com/bounswe/bounswe2024group1/issues/367)
	* [:link: Implement Answer View l](https://github.com/bounswe/bounswe2024group1/issues/365)
	* [:link: Inıtıalize Question W/O Answer](https://github.com/bounswe/bounswe2024group1/issues/363)
- Non-code-related significant issues:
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
---
### Atakan Yaşar
 - Responsibilities: Worked on backend, database and bugs.
 - Main Contributions: Created Class diagram, Backend CI and reviewed backend pull requests.
 - Issues:
   - [:link: [Backend] Set Up Backend #357](https://github.com/bounswe/bounswe2024group1/issues/357)
   - [:link: [Devops] Fix Backend CI #404](https://github.com/bounswe/bounswe2024group1/issues/404)
   - [:link: [Backend] Implement users/{userId}/followers GET endpoint #408](https://github.com/bounswe/bounswe2024group1/issues/408)
   - [:link: [Backend] Add SelfFollowing feature #425](https://github.com/bounswe/bounswe2024group1/issues/425)
 - Additional information: To contribute mobile project, tried to build the mobile project. But failed to build it even though tried to solve the problem for ~10 hours.
---
### Tarık Can Özden
 - Responsibilities: Worked on functional requirements, milestone scenarios and research.
 - Main contributions: Wrote milestone scenarios and functional requirements for personalized recommendation system.
 - Issues:
   - [:link: Personalized Recommendation System](https://github.com/bounswe/bounswe2024group1/issues/345)
   - [:link: Milestone Scenarios](https://github.com/bounswe/bounswe2024group1/issues/347)

 - Additional information: Researched personalized recommendation systems, document embedding techniques and encoder-only models like BERT for text similarities.
--- 

## **The Software**

---

---