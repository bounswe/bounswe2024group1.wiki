# Milestone 2 Report: Group <x>

## Requirements Addressed in This Milestone
## Deliverables 
  | Deliverable | Status        | Notes                           |
  |-------------|---------------|----------------------------------|
  | Feature 1   | Not started   | Add comments as needed          |
  | Feature 2   | In progress   | Include progress details here   |
  | Feature 3   | Completed     | Mention testing and deployment  |

### UX Design Decisions 
1. Copy Code Button in Code Snippets:\
Programmers frequently reuse code snippets, and this feature reduces the effort needed to copy them. So, we introduced a "Copy Code" button for all code snippets, allowing users to easily copy the code without manual selection. We first implemented it for the web platform and then adapted it for the mobile app to maintain consistency.

2. Highlight Low-Level Questions for Beginner Users:\
  Beginner users benefit from easier access to relevant content, enhancing their learning experience. Our solution was to highlight three low-level questions (marked as "Easy") on the tag pages for users with a "Beginner" experience level. We developed this feature for the web platform and mirrored it on the mobile app. Also, updated the documentation to reflect this feature.

3. UX-Driven Keyboard Shortcuts:\
   This feature improves efficiency for power users by streamlining frequent actions. We added keyboard shortcuts for common actions like navigating tags, posting questions, and copying code snippets. To achieve this, we developed shortcuts and ensured their accessibility within the web platform.

4. UX Parity Between Web and Mobile Platforms:\
Consistency fosters familiarity and reduces the learning curve for users transitioning between devices. So, we ensured UI/UX consistency between the web and mobile platforms. We focused on matching aesthetics and functionality across both platforms.

* We also provided [domain-specific user stories](https://github.com/bounswe/bounswe2024group1/wiki/User-Stories) to provide how these design choices improved the experience of our users.


### Standards Utilized
- **Standard Description**  
  Outline the standards used with examples.

### API Documentation

---

## Testing

- **General Test Plan**  
  Describe the overall testing strategy (e.g., unit tests, integration tests, mock data).
  
- **Generated Test Reports**  
  Attach or link unit test reports for:
  - Back-end
  - Front-end
  - Mobile

---

## Planning and Team Process

### Changes Since Milestone 1
- Describe any changes made to improve the process and their impacts.

### Project Plan
- Link to a detailed project plan in your repository or wiki.  
  If applicable, include screenshots of tools like Project Libre or GitHub Projects.


--- 

## Evaluation

### Customer Feedback and Reflections
- Summarize customer feedback.
- Reflect on the status of deliverables and their impact on the project plan.

### Status of the Deliverables and their Impacts
-Evaluation of the status of deliverables and their impact on your project plan (reflection)

### Tools and Processes
- Evaluate tools and processes used for project management.

---

## Individual Contributions
### Nazire Ata
- **Responsibilities**  
  My main responsibility was in the front-end team but I managed to help the back-end team by writing some SPARQL queries. I was also leading the design diagrams part.

- **Main Contributions**  
  In the front-end part, I implemented the question creation logic. Unfortunately, I had a lot of problems with Docker throughout the month so I could not have much progress in the coding part. I finally found a way around the problem but lost a lot of time doing so. So, although my contributions to the front-end may look less than what they should be, I allocated a lot of time for reasons that were not in my control.
  For the documentation, I fixed every design diagram based on the feedback from Milestone 1, created [User Stories] to show how our UX design choices improved our domain-specific features, and updated our requirements almost every week to have our newly made decisions properly documented.
  I also helped the backend team by writing some SPARQL queries.

- **API Contributions**  
  - Endpoint: > POST /api/v1/questions
  - Purpose: To create a new question with associated metadata like tags and difficulty level.
  - Usage: This endpoint is used when a registered user fills out the "Create Question" form on the platform. The form captures the question's title, content, tags, and difficulty level. Upon submission:
The input is validated using a schema.
A POST request is made to the backend with the collected data.
On success, the user is redirected to the newly created question page.
  - Implementation: 
```
import { useCreateQuestion, useSearchTags } from "@/services/api/programmingForumComponents";

const { mutateAsync } = useCreateQuestion({
  onSuccess: (result) => {
    // Invalidate cache and navigate to the new question
    queryClient.invalidateQueries({ queryKey: "getUserData" });
    navigate(`/question/${result.data.id}`);
  },
});

const handleSubmit = async (values) => {
  const tagIds = values.tags.map((tag) => tag.tagId); // Extract tag IDs
  await mutateAsync({
    body: {
      title: values.title,
      content: values.content,
      tagIds,
      difficultyLevel: values.difficultyLevel,
    },
  });
};

```

    - Request:
``` 
POST /api/v1/questions
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "How to implement a sorting algorithm?",
  "content": "Can someone guide me on different sorting approaches?",
  "tagIds": [1, 3],
  "difficultyLevel": "EASY"
}

```
  - Response: Success(201):
```{
  "id": 42,
  "title": "How to implement a sorting algorithm?",
  "tags": [{ "id": 1, "name": "Python" }, { "id": 3, "name": "Sorting" }],
  "difficultyLevel": "EASY",
  "author": { "id": 12, "username": "user123" }
}

```
  - Response: Error (201):
```
{
  "error": "Authentication required."
}

```



- **Code-Related Significant Issues**  
  - Issues that resolved
	* [[Backend] Create SPARQL Queries #444](https://github.com/bounswe/bounswe2024group1/issues/444)  [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/445)
   	* [[Frontend] Implement Question Creation Page #502](https://github.com/bounswe/bounswe2024group1/issues/502) [:link: PR](https://github.com/bounswe/bounswe2024group1/pull/553)
	* [Update Colors to Meet Contrast Requirements of WCAG #476](https://github.com/bounswe/bounswe2024group1/issues/476)

- Issues that reviewed
	* [[Frontend] Implement experience level field in signup #496](https://github.com/bounswe/bounswe2024group1/issues/496)
	* [[Frontend] Implement keyboard shortcuts for the mid-level engineer’s UX #495](https://github.com/bounswe/bounswe2024group1/issues/495)
	* [[Frontend] Add Accessibility tests #482](https://github.com/bounswe/bounswe2024group1/issues/482)
	* [[Frontend] Add tabbability features #481](https://github.com/bounswe/bounswe2024group1/issues/481)


- **Management-Related Significant Issues**  
	* [Update Wiki Home Page #575](https://github.com/bounswe/bounswe2024group1/issues/575)
	* [Fix Use Case Diagrams #520](https://github.com/bounswe/bounswe2024group1/issues/520)
	* [Fix Sequence Diagrams #519](https://github.com/bounswe/bounswe2024group1/issues/519)
	* [Create Customer Milestone 2 Presentation Scenario #515](https://github.com/bounswe/bounswe2024group1/issues/515)
	* [Update Requirements #494](https://github.com/bounswe/bounswe2024group1/issues/494)
	* [Create User Story #493](https://github.com/bounswe/bounswe2024group1/issues/493)


- **Pull Requests**  
   - [ **All merged PR links** ](https://github.com/bounswe/bounswe2024group1/pulls?q=is%3Apr+is%3Aclosed+assignee%3ANazireAta+milestone%3A%22451+-+Customer+Milestone+2+--+MVP+Milestone%22)
  - [:link: Added Question Creation Page Structure](https://github.com/bounswe/bounswe2024group1/pull/553)
  - [:link: Create Queries for Software Library and Computer Science Term](https://github.com/bounswe/bounswe2024group1/pull/463)
  - [:link: Create SPARQL Queries Flow](https://github.com/bounswe/bounswe2024group1/pull/445)


 



### Member: Example
- **Responsibilities**  
  Provide a general description of assigned responsibilities.

- **Main Contributions**  
  Summarize contributions made up to Milestone 2.

- **API Contributions**  
  Document at least one complex API endpoint (development or usage).  
  Include:
  - Example call and response.
  - Context or scenario in which the endpoint is used.

- **Code-Related Significant Issues**  
  Outline significant issues resolved or reviewed.

- **Management-Related Significant Issues**  
  Highlight issues that contributed to project management.

- **Pull Requests**  
  Summarize created, merged, or reviewed pull requests.  
  Mention conflicts (if any) and resolution methods.

- **Additional Contributions**  
  List any additional tasks performed.

