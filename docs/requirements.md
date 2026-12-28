# Requirements

| ID | Requirement | Pass test |
|----|-------------|-----------|
| R1 | Student can type a question. | Empty input or more than 300 characters shows a message. |
| R2 | Answer from the FAQ and show its heading. | "When does the library open?" shows "Library timings". |
| R3 | Give a reply for unknown questions. | "Who won the cricket match?" returns "I do not know. Please contact the office." |
| R4 | Show FAQ text when AI is unavailable. | Without the API key, FAQ text still appears. |
| R5 | Keep the API key out of the code and GitHub. | Repository contains no API key. |
| R6 | Show that the app is running. | /health returns status ok. |
## User Stories

- As a student, I want quick answers so that I need not visit the office.
- As office staff, I want answers only from our FAQ so that rules stay correct.
- As a student, I want to see the source so that I can trust the answer.

Approved by: Shanmugapriya.M Date:28/12/2026