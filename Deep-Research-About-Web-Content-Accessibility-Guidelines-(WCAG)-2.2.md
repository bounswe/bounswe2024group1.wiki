

# Deep Research About Web Content Accessibility Guidelines (WCAG) 2.2

**This document is about the following topics:**

- What is it for? 
- Its benefits for the user and the developer.
- What are the requirements of the standard?
- How will it be enforced in practice?


Implementing the Web Content Accessibility Guidelines (WCAG) 2.2 involves following specific principles and success criteria to make web content accessible to people with disabilities.

## 1. Understand the Four Principles of WCAG

WCAG 2.2 guidelines are organized into four principles that make web content accessible to a broad range of users:

- **Perceivable**: Content must be presented in a way users can perceive (e.g., text alternatives for images).
- **Operable**: User interface components and navigation must be operable (e.g., keyboard accessibility).
- **Understandable**: Content and controls must be understandable (e.g., clear instructions).
- **Robust**: Content must be robust enough to work with a variety of assistive technologies (e.g., compatibility with screen readers).

## 2. Meet Success Criteria for WCAG 2.2 Levels

WCAG defines three levels of conformance: **A**, **AA**, and **AAA**. The goal is to achieve Level AA for a good balance of accessibility. Here’s a high-level summary of each principle’s implementation focus:

### Perceivable
- **Provide Text Alternatives (Level A)**: Use alt text for images, captions for videos, and transcripts for audio.
- **Adaptable Content (Level AA)**: Use semantic HTML to ensure screen readers can interpret page structure.
- **Distinguishable Content**: Ensure sufficient contrast between text and background colors (Level AA) and support users who need to adjust text size without breaking the layout.

### Operable
- **Keyboard Accessible (Level A)**: Make sure all interactive elements (like buttons, links, and forms) can be navigated and used with a keyboard.
- **Time Constraints**: If time limits are used, provide options to adjust or disable them.
- **Navigable Content (Level AA)**: Create clear, descriptive headings and labels, and add multiple ways to navigate the website (e.g., a sitemap).
- **Input Assistance**: Avoid automatically moving users to the next input field. Provide error suggestions and instructions for inputs (Level AA).

### Understandable
- **Readable Text**: Write in plain language and avoid jargon. Provide definitions for any uncommon terms.
- **Predictable Interface**: Ensure that elements behave consistently (e.g., links should not unexpectedly open new windows).
- **Input Assistance (Level A)**: Provide clear instructions and prevent errors with validation and helpful error messages.

### Robust
- **Compatible with Assistive Technologies**: Use ARIA (Accessible Rich Internet Applications) landmarks and roles to make dynamic content accessible. Test content with popular screen readers and browsers to ensure compatibility.

## 3. Implement New Features of WCAG 2.2

WCAG 2.2 includes additional success criteria aimed at improving usability. Here are a few examples:

- **Focus Appearance (Level AA)**: Enhance the visibility of the focus indicator to help keyboard users understand which element is in focus.
- **Dragging Movements (Level AA)**: Ensure that users can operate interactive elements without dragging movements.
- **Target Size (Level AA)**: Interactive elements like buttons should be at least 44x44 CSS pixels.
- **Consistent Help (Level A)**: Make sure users have access to consistent help options, like live chat or help pages.

## 4. Use Accessible Design Techniques

- **Headings and Labels**: Clearly define sections with headings and label form fields accurately.
- **Color and Contrast**: Ensure color contrast meets AA guidelines (4.5:1 for normal text and 3:1 for large text).
- **Responsive Design**: Make sure that the content is usable on mobile devices and does not require horizontal scrolling on smaller screens.

## 5. Test Accessibility

Use automated tools and manual testing to ensure compliance:

- **Automated Tools**: Tools like WAVE, Axe, and Lighthouse help identify many accessibility issues.
- **Manual Testing**: Have users test your site with screen readers (like NVDA or VoiceOver) and only a keyboard to find usability challenges.
- **User Testing**: If possible, conduct testing with individuals who rely on assistive technologies for direct feedback.


## 6. WCAG Levels

WCAG levels help prioritize which guidelines should be met based on legal and usability standards
- Level A (Minimum Accessibility): This is the most basic web accessibility level and represents the bare minimum requirements that must be met for some users to access content. If these guidelines are not met, certain groups of users with disabilities will find it difficult or impossible to interact with or understand the content. Level A guidelines typically focus on:
    - Making content perceivable (e.g., text alternatives for non-text content like images).
    - Basic functionality (e.g., keyboard navigability).
- Level AA (Recommended Accessibility): Level AA includes a broader range of accessibility requirements that address major barriers to accessibility and usability for individuals with disabilities. Meeting Level AA is often legally required, as it provides a solid level of access for most users. Level AA guidelines include:
  - Sufficient color contrast for readability.
  - Descriptive headings and labels.
  - Providing mechanisms for navigation and location awareness.
  - Support for keyboard-only navigation and operation.
- Level AAA (Enhanced Accessibility): This is the highest and most comprehensive level of accessibility. Level AAA guidelines are more advanced and aim to make content accessible to the widest range of users, including those with severe disabilities. However, achieving full AAA compliance is challenging for most sites and applications, so it is generally considered optional unless there’s a specific need. Level AAA guidelines include:
  - Very high color contrast.
  - Options for different presentation styles.
  - Elimination of time limits where possible.
  - Enhanced requirements for minimizing cognitive load.

## 7. Level Examples

**Level AAA**
  -  Users are warned of the duration of any  [user inactivity](https://www.w3.org/TR/WCAG22/#dfn-user-inactivity "any continuous period of time where no user actions occur")  that could cause data loss, unless the data is preserved for more than 20 hours when the user does not take any actions.
[:link:Reference](https://www.w3.org/TR/WCAG22/#timeouts)

 - [Changes of context](https://www.w3.org/TR/WCAG22/#dfn-change-of-context "major changes that, if made without user awareness, can disorient users who are not able to view the entire page simultaneously") are initiated only by user request or a [mechanism](https://www.w3.org/TR/WCAG22/#dfn-mechanism "process or technique for achieving a result") is available to turn off such changes.[:link:Reference](https://www.w3.org/TR/WCAG22/#change-on-request)
 -  Information about the user's location within a  [set of Web pages](https://www.w3.org/TR/WCAG22/#dfn-set-of-web-pages "collection of web pages that share a common purpose and that are created by the same author, group or organization")  is available. [:link:Reference](https://www.w3.org/TR/WCAG22/#location)

**Level AA**
 - More than one way is available to locate a [Web page](https://www.w3.org/TR/WCAG22/#dfn-web-page-s "a non-embedded resource obtained from a single URI using HTTP plus any other resources that are used in the rendering or intended to be rendered together with it by a user agent") within a [set of Web pages](https://www.w3.org/TR/WCAG22/#dfn-set-of-web-pages "collection of web pages that share a common purpose and that are created by the same author, group or organization") except where the Web Page is the result of, or a step in, a [process](https://www.w3.org/TR/WCAG22/#dfn-processes "series of user actions where each action is required in order to complete an activity"). [:link:Reference](https://www.w3.org/TR/WCAG22/#multiple-ways)
 -  The  [human language](https://www.w3.org/TR/WCAG22/#dfn-human-language-s "language that is spoken, written or signed (through visual or tactile means) to communicate with humans")  of each passage or phrase in the content can be  [programmatically determined](https://www.w3.org/TR/WCAG22/#dfn-programmatically-determinable "determined by software from author-supplied data provided in a way that different user agents, including assistive technologies, can extract and present this information to users in different modalities")  except for proper names, technical terms, words of indeterminate language, and words or phrases that have become part of the vernacular of the immediately surrounding text.[:link: Reference](https://www.w3.org/TR/WCAG22/#language-of-parts)

**LEVEL A**

- [Labels](https://www.w3.org/TR/WCAG22/#dfn-labels "text or other component with a text alternative that is presented to a user to identify a component within Web content")  or instructions are provided when content requires user input.[:link:Reference](https://www.w3.org/TR/WCAG22/#labels-or-instructions)
- Information previously entered by or provided to the user that is required to be entered again in the same  [process](https://www.w3.org/TR/WCAG22/#dfn-processes "series of user actions where each action is required in order to complete an activity")  is either:

  -   auto-populated, or
  -   available for the user to select.

   Except when:

  -   re-entering the information is  [essential](https://www.w3.org/TR/WCAG22/#dfn-essential "if removed, would fundamentally change the information or functionality of the content, and information and functionality cannot be achieved in another way that would conform"),
  -   the information is required to ensure the security of the content, or
  -   previously entered information is no longer valid.
 
  [:link:Reference](https://www.w3.org/TR/WCAG22/#redundant-entry)
-  When any  [user interface component](https://www.w3.org/TR/WCAG22/#dfn-user-interface-components "a part of the content that is perceived by users as a single control for a distinct function")  receives focus, it does not initiate a  [change of context](https://www.w3.org/TR/WCAG22/#dfn-change-of-context "major changes that, if made without user awareness, can disorient users who are not able to view the entire page simultaneously"). [:link:Reference](https://www.w3.org/TR/WCAG22/#unusual-words)