# Meeting Note – Chatbot-Based Time Management Website

**Date**: April 11, 2025  
**Client**: Siyang Shen  
**Developer**: Junxian Yu  
**Development Tool**: Cursor AI  
**Platform**: Web-based application  
**Estimated Project Duration**: Approximately 2 months

---

## 1. Key Decisions & Action Items

| Decision/Agreement                                                                 | Owner         | Due Date     |
|-------------------------------------------------------------------------------------|---------------|--------------|
| Core MVP will focus on chatbot-based time logging and feedback                     | Junxian Yu    | April 15     |
| Natural language input will support shorthand like “Re 3h”                         | Junxian Yu    | April 17     |
| Database schema setup (MySQL) to support activity logs and user data               | Junxian Yu    | April 20     |
| Personalized feedback language will be implemented as a priority                   | Junxian Yu    | April 25     |
| Client will provide a list of common usage scenarios and time logging expressions  | Siyang Shen   | April 13     |
| Scenario-based visualizations marked as secondary features                         | Both          | -            |
| Weekly check-in meetings to be scheduled every Thursday                            | Siyang Shen   | Ongoing      |

---

## 2. Requested Features, Changes, and Clarifying Questions

### Confirmed Features

- Natural language time input (e.g., “Re 3h” becomes “Read for 3 hours”)
- Personalized feedback and supervision from the chatbot
- Tailored time management strategies based on user history
- Clean and minimal web user interface

### Nice-to-Have Features

- Interactive data visualization (timeline or calendar view)
- Gamified feedback to enhance engagement

### Requested Changes

- Ability to edit or delete logged items via the chatbot interface
- Support for both shorthand and full expression recognition
- Optional daily summary output from the chatbot

### Clarifying Questions from Developer

1. What tone should the chatbot use? (e.g., friendly, professional, humorous)
2. Should time entries be categorized into types (e.g., work, personal, health)?
3. Will user login/account management be required in the MVP?
4. Is mobile responsiveness a must-have for the first release?

---

## 3. Timeline and Challenges

### Project Timeline

| Phase       | Milestone                                    | Due Date     | Status       |
|-------------|----------------------------------------------|--------------|--------------|
| Phase 1     | User research and input scenario collection  | April 13     | In progress  |
| Phase 2     | Database setup and chatbot input parser (NLP) | April 20     | Not started  |
| Phase 3     | Feedback engine and customization logic       | April 25     | Pending      |
| Phase 4     | Front-end development (React + Tailwind)      | May 1        | Not started  |
| Phase 5     | System integration and test case scenarios    | May 10       | Pending      |
| Phase 6     | Optional data visualization module            | May 17       | Backlog      |
| Phase 7     | Internal testing and iteration                | May 24       | Pending      |
| Final Phase | User testing and polish                       | June 1       | Scheduled    |

### Potential Challenges

- Handling varied and ambiguous natural language inputs
- Designing adaptive yet consistent chatbot feedback tone
- Balancing personalization with performance in real time
- Addressing privacy concerns for user time data
- Avoiding feature creep from non-core features like visualization
- Staying on schedule while using a code generation tool (Cursor AI)

---

## Summary

This meeting established the scope and direction for the development of a chatbot-based time management application. The initial focus is on natural language logging and personalized feedback. Visualizations and advanced features may be added if time allows. Weekly progress meetings are planned to keep development aligned with project goals.
