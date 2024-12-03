# Domain-Specific Features

## Overview
Our platform implements several unique features specifically designed for the programming Q&A domain. These features enhance the user experience by providing targeted assistance and personalized content based on programming expertise and interests.

## Key Domain-Specific Features

### 1. Experience-Based User Classification
- **Feature Description**: Users are classified based on their programming experience level
- **Categories**:
  - Beginner
  - Intermediate
  - Advanced
- **Implementation Details**:
  - Required during registration
  - Used for content recommendation
  - Affects question visibility and highlighting
  
![Experience Level Selection](https://github.com/user-attachments/assets/38f9065d-3128-4f8e-835d-e6786bf924ac)

### 2. Question Difficulty Tagging
- **Feature Description**: Questions are tagged with difficulty levels to match user expertise
- **Levels**:
  - Easy
  - Medium
  - Hard
- **Smart Matching**:
  - Easy questions are highlighted for beginners
  - Helps users find questions matching their skill level
  
![Difficulty Level Tagging](https://github.com/user-attachments/assets/8711fa98-4395-40fe-a41f-1cfeb6a62596)


### 3. Specialized Tag System
- **Feature Description**: Comprehensive tag system specifically designed for programming content
- **Tag Categories**:
  - Programming Languages (e.g., Python, Java)
  - Programming Paradigms (e.g., OOP, Functional)
  - Computer Science Terms
  - Software Libraries
  - User-Defined Tags
- **Enhanced Metadata**:
  - Language-specific information (file extensions, inception year)
  - Official documentation links
  - Stack Exchange tag integration
  
![Tag System](https://github.com/user-attachments/assets/60f91c41-791d-471c-aebe-6ada3531a58b)


### 4. Code Execution Environment
- **Feature Description**: Built-in code execution capability for multiple programming languages
- **Supported Languages**:
  - Python 3
  - Java
  - JavaScript
  - C
  - C++
  - C#
  - Go
- **Features**:
  - Real-time code execution
  - Input/output support
  - Error handling
  - Execution time tracking
  
![Code Execution](https://github.com/user-attachments/assets/f571417e-b022-4cd7-bbd3-41ad5f0027ae)


## Why These Features Matter

### Beginner-Focused Content Matching
Our system specifically highlights easy questions for beginner users, ensuring they can find appropriate content for their skill level while building confidence in their programming journey.

### Code-Centric Approach
The integrated code execution environment provides a seamless way to test and verify solutions directly within the platform, enhancing the learning and problem-solving experience.

### Programming-Specific Knowledge Organization
The specialized tag system and metadata integration with Wikidata provides rich context about programming concepts, making it easier to navigate and learn about different technologies.

## Implementation Examples

### Experience Level and Question Difficulty Matching
```
{
  "user": {
    "experienceLevel": "BEGINNER",
    "followedTags": ["python", "javascript"]
  },
  "questionHighlight": {
    "difficultyLevel": "EASY",
    "tags": ["python"],
    "highlighted": true
  }
}
```

### Tag Metadata Example
```
{
  "tagId": "python",
  "name": "Python",
  "type": "PROGRAMMING_LANGUAGE",
  "fileExtension": ".py",
  "officialWebsite": "https://www.python.org",
  "stackExchangeTag": "python",
  "inceptionYear": "1991"
}
```


## Related Commits
- [add experience and highlighted questions](https://github.com/bounswe/bounswe2024group1/pull/498/commits/3ece6449785c6874dc2bd24d3ea12365177cbde2)
- [Experience level implemented and linked with User Entity.](https://github.com/bounswe/bounswe2024group1/pull/498/commits/6f1b8218897e1d1788557edea57b0fc4345e8923)
- [Implement highlighted questions in the Questions Page](https://github.com/bounswe/bounswe2024group1/pull/498/commits/3f164482485847ecd00beb1b5354e6082b5a4947)
- [implement code snippets](https://github.com/bounswe/bounswe2024group1/pull/406/commits/18ce1e91ccfa16ee72b93cb9a30f17994b9edd4e)


## Milestone-3 Enhancements

**Community Voting**:

- Users can vote on the difficulty of questions
- Most voted difficulty level is displayed
- Helps maintain accurate difficulty classifications

**Question and Tag Linking**:
- Users can link related questions and tags using their slugs when creating new content
- Improves content discoverability and knowledge connection
- Example usage: `[question:how-to-use-python]` or `[tag:python]`

**Reputation System**:
- **Feature Description**: Domain-specific reputation system based on programming contributions
- **Earning Points**:
  - Question upvotes
  - Answer upvotes
- **Benefits**:
  - Establishes expertise in specific programming areas
  - Influences content visibility
  - Enhances user credibility

**Smart Feed System**:
- **Feature Description**: Personalized content delivery based on programming interests
- **Feed Types**:
  - Top Rated
  - Recommended (for registered users)
- **Recommendation Factors**:
  - User's experience level
  - Previously upvoted questions
  - Followed tags and users
  - Programming language preferences
