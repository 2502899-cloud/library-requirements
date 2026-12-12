# Software Requirements Specification: Online Library System

## Version History

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| 0.1 | 03-Jan | A. Khan | | Initial draft |
| 1.0 | 20-Jan | A. Khan | Library Director | Baseline approved |

## Requirements

| ID | Requirement | MoSCoW | Source | Acceptance Criteria | Status |
|---|---|---|---|---|---|
| REQ-001 | The system shall allow visitors to register as members using their name, member ID, and email. | Must | Librarian interview | Duplicate member IDs are rejected; a confirmation email is sent. | Approved |
| REQ-002 | The system shall allow registered members to log in using their email and password. | Must | Student survey | After 3 failed login attempts, the account is locked for 15 minutes. | Approved |
| REQ-003 | The system shall allow members to search the catalogue by title, author, or ISBN. | Must | Student survey | Partial title searches return matching books; no matches display "No results found". | Approved |
| REQ-004 | The system shall allow registered members to borrow up to 5 books at a time. | Must | Librarian interview | A sixth borrow attempt is refused with an explanatory message. | Approved |
| REQ-005 | The system shall allow librarians to record returned books and mark them as available. | Must | Issue-desk observation | After a return is recorded, the book appears as Available in search. | Approved |
| REQ-006 | The system shall set a loan period of 14 days and display the due date. | Must | Library policy document | Due date equals borrow date plus 14 days and appears on the borrow confirmation. | Approved |
| REQ-007 | The system shall calculate overdue fines at Rs.20 per day after a 3-day grace period. | Should | Workshop | Fine = Rs.20 × (days late − 3), with a minimum of Rs.0. A book 5 days late costs Rs.40. | Approved |
| REQ-008 | The system shall email a reminder 2 days before a book's due date. | Should | Student survey | A reminder email is sent 48 hours before the due date. | Approved |
| REQ-009 | The system shall allow members to reserve books that are currently on loan. | Should | Student survey | The member is notified when the book is returned; the reservation is held for 2 days. | Approved |
| REQ-010 | The system shall allow librarians to add, edit, and remove catalogue records. | Must | Librarian interview | A new record appears in search results immediately after saving. | Approved |
| REQ-011 | The system shall return search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Should | Workshop with IT team | A load test shows 95th-percentile response time of 3 seconds or less. | Approved |
| REQ-012 | The system shall suggest up to 5 books based on a member's borrowing history. | Could | Workshop | Recommendations exclude books the member has already borrowed. | Approved |
| REQ-013 | The system shall provide a native mobile application. | Won't (this release) | Student survey | Not applicable: deferred to a later release. | Deferred |

