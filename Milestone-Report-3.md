# Milestone 3 Report: Group 1

<!-- Add a brief introduction about the milestone and its goals -->
This report outlines the progress, achievements, challenges, and reflections from the third and final milestone of our project. It also includes documentation, release notes, and individual contributions of team members.

---

## Executive Summary

### Project Status
<!-- Summarize the current state of the project. -->
- **Completed Features**:
  - List completed features here.
- **In Progress**:
  - List ongoing tasks and their status.
- **Challenges**:
  - Outline major technical or project-related challenges faced.
- **Deviations**:
  - Note any deviations from the original plan and justify them.

### Project Deliverables
| **Deliverable** | **Status** |
| --------------- | ---------- |
| [Github Repository](#) | Completed ✔️ |
| [Deployed Application](#) | Completed ✔️ |
| [Software Design Documents](#) | Completed ✔️ |
| [Meeting Notes](#) | Completed ✔️ |
| [API Documentation](#) | Completed ✔️ |

### Final Release Notes
<!-- Summarize updates and fixes in the final release. -->
- **Release Version**: `0.9.0`
- **Tag Name**: `customer-presentation-3`
- **Key Changes**:
  - Highlight major additions, updates, and bug fixes.
- **Known Issues**:
  - List any known but unresolved issues.

### Changes to the Development Process
- **Improved API Consistency and Functionality**:
As the group noticed some API behavior inconsistencies, the backend team focused on refining endpoints to ensure proper alignment with system requirements. These changes significantly reduced API errors and streamlined the frontend and mobile integrations. Examples include:

  - Fixing the GetTagDetails endpoint to ensure accurate "following" status (Issue #667).
  - Resolving issues with user-specific data retrievals, such as bookmarks and follower counts (Issues #630, #681).
- **Focus on User Experience (UX) and Accessibility**:
The frontend team prioritized addressing UX and accessibility issues identified during testing and demo sessions. These efforts brought the application closer to compliance with WCAG 2.2 standards, improving user usability. Key improvements include:

  - Adding fallback images for missing profile pictures (Issue #679).
  - Fixing accessibility-related issues such as tab navigation and image alt text (Issue #644).
  - Implementing UX enhancements like code snippet previews and a smoother tag badge navigation experience (Issues #631, #687).
- **Data-Driven Enhancements**:
To improve user engagement and personalization, the team introduced features leveraging backend capabilities. These changes provided a more tailored and functional user experience during demos:

  - Sorting questions based on top-rated or recent activity (Issue #662).
  - Implementing personalized question recommendations by prioritizing questions from followed users and tags (Issues #689, #627).
  - Adding mock data to simulate a realistic user experience (Issue #683).

- **Improved Development and Testing Workflow**:
The team addressed critical workflow challenges, especially in testing and deployment. These improvements minimized bugs and provided clearer visibility into project status for all stakeholders:

  - Enhanced Test Coverage: Unit, integration, and system-level tests were generated for backend, frontend, and mobile components (Issue #686).
  - Final Release Notes: A structured process for summarizing updates and known issues was introduced for the final release (Issue #684).

- **Streamlined Documentation**
The team adopted a more structured approach to documentation to ensure all artifacts were complete and accessible:

  - Documented all UX design decisions and user scenarios to highlight core functionalities (Issues #658, #689).
- **Comments on Changes:**
These process improvements mainly had impact on the listed aspects of the project:

  - Reduced Integration Issues: Backend fixes and improved testing reduced friction for frontend and mobile teams.
  - Enhanced Customer Satisfaction: UX improvements addressed critical customer feedback from the previous demo.
  - Faster Development Cycles: A cleaner workflow and focused documentation minimized delays caused by unclear requirements or technical debt.


### Final Milestone Demo Reflections
<!-- Reflect on the demo and lessons learned. -->
- **What Went Well**:
  - Summarize successful aspects of the demo.
- **Challenges and Improvements**:
  - Describe challenges faced during the demo and lessons learned.
- **What Could Be Done Differently**:
  - Highlight areas where changes at the start could have streamlined the process.

---

## Progress Based on Teamwork

### Worked Performed by Team Members

## Summary of Work Performed by Each Team Member

| **Team Member**       | **Group/Subgroup**       | **Responsibilities**                                                                 | **Main Contributions**                                                                                                    | **Pull Requests**                                                                                 | **Significant Issues Addressed**                                                                  | **Unit Tests**                           |
|-----------------------|--------------------------|------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------|
| Mehmet Efe Akça       | Backend                  | API development, bug fixes, backend testing                                        | - Implemented sorting endpoints<br>- Fixed tag-related bugs ([#667](https://github.com/bounswe/bounswe2024group1/issues/667), [#681](https://github.com/bounswe/bounswe2024group1/issues/681))<br>- Backend reputation point system ([#642](https://github.com/bounswe/bounswe2024group1/issues/642)) | [#630](https://github.com/bounswe/bounswe2024group1/pulls/630)                                  | Resolved API inconsistency, added performance optimizations                                       | Added backend unit tests for API endpoints |
| Nazire Ata            | Frontend                 | Frontend development, accessibility improvements                                   | - Addressed accessibility standards ([#644](https://github.com/bounswe/bounswe2024group1/issues/644))<br>- Enhanced question previews and code snippets ([#633](https://github.com/bounswe/bounswe2024group1/issues/633), [#631](https://github.com/bounswe/bounswe2024group1/issues/631))<br>- Implemented Question Edit([#641](https://github.com/bounswe/bounswe2024group1/issues/641)) | [ **All merged PR links** ](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+assignee%3ANazireAta+milestone%3A%22451+-+Customer+Milestone+3+-+Final+Product%22) | Improved WCAG compliance, fixed broken UI components, added features to Question Page                                             | Added unit tests for question difficulty rating and question edit |
| Atakan Yaşar          | Mobile                   | Mobile UI development, feature additions                                           | - Implemented profile pages and home filters ([#666](https://github.com/bounswe/bounswe2024group1/issues/666), [#650](https://github.com/bounswe/bounswe2024group1/issues/650))<br>- Improved mobile UI elements ([#663](https://github.com/bounswe/bounswe2024group1/issues/663)) | [#650](https://github.com/bounswe/bounswe2024group1/pulls/650)                                  | Addressed UI responsiveness, filter functionality                                               | Added mobile-specific unit tests          |
| Aslı Gök             | Documentation/Frontend    | Scenario documentation, frontend fixes                                              | - Wrote test scenarios ([#658](https://github.com/bounswe/bounswe2024group1/issues/658))<br>- Fixed frontend UI issues ([#636](https://github.com/bounswe/bounswe2024group1/issues/636))                                     | [#636](https://github.com/bounswe/bounswe2024group1/pulls/636)                                  | Improved UI clarity and tag handling                                                           | Assisted in frontend testing              |
| Enes Baser            | Backend                  | Backend data handling, feature implementations                                     | - Added backend support for tag sorting ([#653](https://github.com/bounswe/bounswe2024group1/issues/653))<br>-  Implemented a question difficulty rating endpoint ([#590](https://github.com/bounswe/bounswe2024group1/issues/590))<br>- Fixed incorrect question count in GET /search/tags ([#591](https://github.com/bounswe/bounswe2024group1/issues/591))<br>- Retrieved questions and answers in user profiles ([#598](https://github.com/bounswe/bounswe2024group1/issues/598))<br>-  Fixed code execution results returning 200 ([#603](https://github.com/bounswe/bounswe2024group1/issues/603))<br>-  GET /users/{id}/followed-tags now returns tags a user follows ([#604](https://github.com/bounswe/bounswe2024group1/issues/604))<br>-  Return difficulty of questions in `searchQuestions` and `getQuestionById` ([#611](https://github.com/bounswe/bounswe2024group1/issues/611))<br>- Implemented reputation point feature ([#642](https://github.com/bounswe/bounswe2024group1/issues/642))<br>-  Retrieved tags in sorted order based on question count linked to the tag ([#653](https://github.com/bounswe/bounswe2024group1/issues/653))<br>-  Limited tag creation ([#657](https://github.com/bounswe/bounswe2024group1/issues/657))                 | [🔗 All merged PR links](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+assignee%3AEnesBaserr+milestone%3A%22451+-+Customer+Milestone+3+-+Final+Product%22+is%3Aclosed)                                  | Fixed backend inconsistencies, improved queries                                                | Wrote unit tests for new backend features  |
| Çağatay Çolak            | Backend                  |   |  |  |  | |
| Tarık Can Özden            | Backend                  |   |  |  |  | |
### Addressed Requirements

| **Requirement**                  | **Status**        |
| -------------------------------- | ----------------- |
| [Requirement 1.1 - Registration](#) | Completed ✔️      |
| [Requirement 1.4 - Feed](#)      | Completed ✔️      |
| ...                              | In Progress ⏳    |

---

### API Endpoints
<!-- List API endpoints and link to API documentation. -->
- **API Documentation**: [Link to API Docs](#)
- **Example Endpoints**:
  - **POST /api/v1/questions**: Create a question.
  - **GET /api/v1/tags**: Fetch tags.


## User Interface / User Experience
### Links to Code
- [Frontend UI Code](https://github.com/bounswe/bounswe2024group1/tree/main/frontend)
- [Mobile UI Code](https://github.com/bounswe/bounswe2024group1/tree/main/mobile)

### Screenshots of Implemented Interfaces
[Web Interface](https://github.com/bounswe/bounswe2024group1/wiki/Additional-Scenario-&-Mockups) can be easily seen in our Mockups.
Here are the Mobile Interface screenshots:

### W3C Standards
Our team placed a strong emphasis on meeting W3C standards, particularly focusing on accessibility and usability to ensure a seamless user experience. Key improvements aligned with WCAG 2.2 guidelines included:

- **Improved Screen Reader Compatibility:**
All web components now include proper ARIA attributes to enhance accessibility for users relying on assistive technologies. For instance, form inputs and buttons have descriptive labels to ensure navigation clarity.
- **Keyboard Navigation:**
The navigation flow has been optimized for keyboard-only users. Users can now efficiently navigate between interactive components using Tab and Shift+Tab without loss of focus.
- **Color Contrast Adjustments:**
Text contrast and button designs were adjusted to meet WCAG's minimum contrast ratio requirements. This improves readability for users with visual impairments.
- **Fallback Mechanisms:**
Visual content, such as profile pictures and tag badges, includes fallback options (e.g., placeholder images or text alternatives) when primary resources fail to load.
- **Responsive Design:**
The UI adheres to responsive design principles, ensuring a consistent and accessible experience across web, mobile, and tablet devices. This includes proper viewport handling and content scaling.

### Scenarios
We created many scenarios throughout the semester, The first one was to showcase the functionalities we were planning to implement, and the second document was to showcase the domain-specificity of our application. The scenarios capture the seamless integration of frontend, backend, and mobile components while emphasizing accessibility improvements. Each step was validated with test cases to ensure consistency and performance.
Scenarios can be found on the links:
- [Scenario & Mockups](https://github.com/bounswe/bounswe2024group1/wiki/Scenario-Mockups)
- [Additional Scenario & Mockups](https://github.com/bounswe/bounswe2024group1/wiki/Additional-Scenario-&-Mockups)

---

## Project Artifacts

### Manuals
- **User Manual**: Instructions for end-users.
- **System Manual**: 
  - **System Requirements**
	- We have `./frontend`, `./backend` and `./mobile` directories that each contain the respective codebase for the frontend, backend and mobile applications. Prerequisites for running and testing application are as follows :
	   - **Git**: Ensure that Git is installed on your system to clone the repository.
	   -  **Docker 2.20.0 or above**: Ensure that Docker is installed on your system to run and test the application.
	 -  **1. Cloning the Repository**

		-   Open a terminal or command prompt and navigate to the directory where you want to store the project.
		-   Clone the repository using Git:  
		    `git clone <repository-url>`  
		-   After cloning, navigate into the repository root directory:   
		    `cd <repository-name>` 
	    

	 -  **2. Installing Docker**
	
		-   Download and install Docker Desktop (2.20.0 or above) from the official website: [Docker Official Website](https://www.docker.com/).
		-   Follow the installation instructions for your operating system.
		-   Verify the installation by running:   
		    `docker --version`    
		-   Ensure Docker is running before proceeding to the next steps.
	  -  **3. Setting Up and Running the Application**

			-   Navigate to the root folder of the project:   
			    `cd ./<repository-name>` 
			    
			-   Start the application using Docker Compose: 
			    `docker compose up -d` 
			    
			-   This command will build and deploy the containers for the frontend, backend in detached mode.
### UI/UX Artifacts
- **UI Designs**:
  - Link to user interface code and screenshots.
- **W3C Standards**:
  - Details on implementing WCAG 2.2 standards.

### Scenarios
<!-- Describe an end-to-end scenario showcasing core features. -->
- **Scenario**: Describe how a user interacts with the system to achieve a specific goal.

---

## Individual Contributions

### Member: Enes Baser
- **Responsibilities**:
  - Worked on backend development & maintenance for the project..
- **Main Contributions**:
  - Reviewed all backend related issues, pull requests and unit tests. Managed backend service flows and reviewed new endpoints and maintained quality of previous endpoints..
- **Code-Related Significant Issues**:
  - * [(Backend) Question difficulty rating endpoint](https://github.com/bounswe/bounswe2024group1/issues/590)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/637)
	* [(Backend) Fix incorrect question count in GET /search/tagst](https://github.com/bounswe/bounswe2024group1/issues/591)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/597)
	* [ (Backend) Retrieve questions and answers in user profile](https://github.com/bounswe/bounswe2024group1/issues/598)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/599)
	* [  (Backend) Fix Code Execution results returning 200](https://github.com/bounswe/bounswe2024group1/issues/603)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/625)
	*  [ (Backend) GET /users/{id}/followed-tags returning tags a user follows](https://github.com/bounswe/bounswe2024group1/issues/604)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/628)
	* [(Backend) Return difficulty of questions in searchQuestions and getQuestionById](https://github.com/bounswe/bounswe2024group1/issues/611)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/626)
	* [(Backend) Implement Reputation Point Feature](https://github.com/bounswe/bounswe2024group1/issues/642)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/643)
	* [(Backend) Retrieve tags in sorted order based on question count linked to that tag](https://github.com/bounswe/bounswe2024group1/issues/653)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/654)
	* [(Backend) Tag Creation will be limited](https://github.com/bounswe/bounswe2024group1/issues/657)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/654)
- **Management-Related Significant Issues**:
  - Dealed with testing strategy of backend and tools in order to generate test coverage report.
- **Pull Requests**: 
  - Personal Pull Requests linked with related issues above. 
- **Unit Tests**:
Unit tests are implemented for the backend services as follows :

  - Authentication Service
  - User Service
  - Question Service
  - Also integrated the test report tool into backend to see visual content of test coverage result in proper format.
- **Additional Contributions**:
  

### Member: Nazire Ata
### Nazire Ata
- **Responsibilities**
  My main responsibility was in the front-end team. I was also responsible for updating most of the documentation to keep up with our decisions.

- **Main Contributions**
  In the front-end part, I implemented many features in the Question Page, namely the code snippets, previews, difficulty rating, and Question edit functionality. I was also responsible for Accessibility issues in the Web and Mobile application design. I manually checked every page we had, and fixed the related accessibility issues.
  For the documentation, I added due dates on our project roadmap right when we got the feedback related to it. I created some additional [Scenarios & Mockups] to showcase our domain-specific features and updated our requirements to have our newly made decisions properly documented.


- **Code-Related Significant Issues**
  - Issues that resolved:
	* [[Frontend] Tag Badge Link Issue #687](https://github.com/bounswe/bounswe2024group1/issues/687)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/688)
	* [[Frontend] Add Fallback for Missing Profile Pictures #679](https://github.com/bounswe/bounswe2024group1/issues/679)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/680)
    * [[Frontend] Accessibility Issues #644](https://github.com/bounswe/bounswe2024group1/issues/644)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/648)
	* [[Frontend] Implement Edit Question Functionality #641](https://github.com/bounswe/bounswe2024group1/issues/641)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/675)
	* [[Frontend] Add Preview to Questions #633](https://github.com/bounswe/bounswe2024group1/issues/633)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/634)
   	* [[Frontend] Add Code Snippets to Questions #631](https://github.com/bounswe/bounswe2024group1/issues/631)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/632)	
	* [[Frontend] Implement Question Difficulty Rating UI #606](https://github.com/bounswe/bounswe2024group1/issues/606)[:link:PR](https://github.com/bounswe/bounswe2024group1/pull/645)

  - Issues that reviewed
	* [[Backend] Retrieve tags in sorted order based on question count linked to that tag #653](https://github.com/bounswe/bounswe2024group1/issues/653)
	* [[Frontend] Implement Glossary Page for Tag Subtypes #652](https://github.com/bounswe/bounswe2024group1/issues/652)
	* [[Frontend] Show Author for Programming Language Tags #636](https://github.com/bounswe/bounswe2024group1/issues/636)


- **Management-Related Significant Issues**
	* [Add Due Dates to Roadmap #690](https://github.com/bounswe/bounswe2024group1/issues/690)
	* [Create Scenarios to Depict Domain-Specifity #629](https://github.com/bounswe/bounswe2024group1/issues/629)
	* [Update Requirements #610](https://github.com/bounswe/bounswe2024group1/issues/610)
	


- **Pull Requests**
   - [ **All merged PR links** ](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+assignee%3ANazireAta+milestone%3A%22451+-+Customer+Milestone+3+-+Final+Product%22)
  - [:link: Frontend/feature/fix tag badge routing](https://github.com/bounswe/bounswe2024group1/pull/688)
  - [:link: Added default profile picture](https://github.com/bounswe/bounswe2024group1/pull/680)
  - [:link: Implement Question Edit](https://github.com/bounswe/bounswe2024group1/pull/675)
  - [:link: Fix Accessibility Issues](https://github.com/bounswe/bounswe2024group1/pull/648)
  - [:link: Add Difficulty Rating to Questions](https://github.com/bounswe/bounswe2024group1/pull/645)
  - [:link: Add Preview to Question](https://github.com/bounswe/bounswe2024group1/pull/634)
  - [:link: Add Code Snippets to Question](https://github.com/bounswe/bounswe2024group1/pull/632)



- **Unit Tests**
  1. Question Difficulty Voting 
  - want: updates difficulty counts when voting. Step by step explanation is provided below, for full implementation, see [Related PR](https://github.com/bounswe/bounswe2024group1/pull/645/files#diff-18019bb6d147f881420bfeb99ef57e0b575dfc5360846f5c1a3ab9070b4258c0)
  - Mock Authentication Store:
```
vi.mocked(useAuthStore).mockReturnValue({
  selfProfile: { id: 2 },
  token: "mock-token",
});

```
Render DifficultyBar Component:
```
render(
  <MemoryRouter initialEntries={["/question/1"]}>
    <Routes>
      <Route
        path="/question/:questionId"
        element={
          <DifficultyBar
            questionId={1}
            easyCount={5}
            mediumCount={3}
            hardCount={2}
          />
        }
      />
    </Routes>
  </MemoryRouter>,
);
```
Simulate Voting:
```
const mediumButton = screen.getByText("Medium");
fireEvent.click(mediumButton);
```
Verify Updated Counts:
```
expect(await screen.findByText("Easy: 0 votes")).toBeInTheDocument();
expect(await screen.findByText("Medium: 1 votes")).toBeInTheDocument();
expect(await screen.findByText("Hard: 0 votes")).toBeInTheDocument();
```
2. Question Edit  [Related PR](https://github.com/bounswe/bounswe2024group1/pull/645/files#diff-18019bb6d147f881420bfeb99ef57e0b575dfc5360846f5c1a3ab9070b4258c0)


