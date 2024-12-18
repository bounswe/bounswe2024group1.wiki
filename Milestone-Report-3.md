# Milestone 3 Report: Group 1

<!-- Add a brief introduction about the milestone and its goals -->
This report outlines the progress, achievements, challenges, and reflections from the third and final milestone of our project. It also includes documentation, release notes, and individual contributions of team members.

---

## Executive Summary
<!-- Provide a detailed summary of your project status with subheaders -->
### Project Overview
- Summarize the project's goals and scope.
- Highlight how the project aligns with customer requirements and expectations.

### Key Deliverables
- **Software Package**: Fully developed, tested, and deployed software.
- **Documentation**: Includes API documentation, manuals, and project reports.
- **Artifacts**: Software design documents, UML diagrams, and user scenarios.

### Current Status
- The software has been deployed successfully.
- All critical requirements have been addressed and tested.
- Final integration and validation of the system are complete.

### Key Achievements
- List major accomplishments during this milestone.
  - Successful deployment.
  - Completion of user-specific requirements.
  - Enhanced system stability and performance.

### Remaining Tasks
- Note any minor pending issues, with plans for resolution.

### Lessons Learned
- Highlight key lessons learned throughout the project lifecycle.

---

## Progress Based on Teamwork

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

### Final Release Notes
<!-- Summarize updates and fixes in the final release. -->
- **Release Version**: `0.9.0`
- **Tag Name**: `customer-presentation-3`
- **Key Changes**:
  - Highlight major additions, updates, and bug fixes.
- **Known Issues**:
  - List any known but unresolved issues.

---

## Changes to Development Process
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


---

## Final Milestone Demo Reflections
<!-- Reflect on the demo and lessons learned. -->
- **What Went Well**:
  - Summarize successful aspects of the demo.
- **Challenges and Improvements**:
  - Describe challenges faced during the demo and lessons learned.
- **What Could Be Done Differently**:
  - Highlight areas where changes at the start could have streamlined the process.

---

## Deliverables Summary

### 1. Project Deliverables
| **Deliverable** | **Status** |
| --------------- | ---------- |
| [Github Repository](#) | Completed ✔️ |
| [Deployed Application](#) | Completed ✔️ |
| [Software Design Documents](#) | Completed ✔️ |
| [Meeting Notes](#) | Completed ✔️ |
| [API Documentation](#) | Completed ✔️ |

---

### 2. Addressed Requirements

| **Requirement**                  | **Status**        |
| -------------------------------- | ----------------- |
| [Requirement 1.1 - Registration](#) | Completed ✔️      |
| [Requirement 1.4 - Feed](#)      | Completed ✔️      |
| ...                              | In Progress ⏳    |

---

### 3. API Endpoints
<!-- List API endpoints and link to API documentation. -->
- **API Documentation**: [Link to API Docs](#)
- **Example Endpoints**:
  - **POST /api/v1/questions**: Create a question.
  - **GET /api/v1/tags**: Fetch tags.

---

## Testing and Deployment

### Testing
- **General Test Plan**: Link to testing plan.
- **Test Reports**:
  - [Backend Test Report](#)
  - [Frontend Test Report](#)
  - [Mobile Test Report](#)

### Deployment
- **Deployed Application**: Link to deployed system.
- **Build Instructions**:
  - Include Docker instructions and database setup details.

---

## Project Artifacts

### Manuals
- **User Manual**: Instructions for end-users.
- **System Manual**: System requirements, installation steps, and emulator usage.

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

### Member: <Example>
- **Responsibilities**:
  - Summarize key responsibilities.
- **Main Contributions**:
  - Highlight primary tasks and achievements.
- **API Contributions**:
  - Example endpoint with usage, request, and response.
- **Code-Related Significant Issues**:
  - List issues resolved or reviewed.
- **Management-Related Significant Issues**:
  - Outline non-code contributions (e.g., documentation, testing).
- **Pull Requests**:
  - List major PRs created and reviewed.
- **Additional Contributions**:
  - Any extra work worth noting.

