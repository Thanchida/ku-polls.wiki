# KU POLLS Iteration 2 Plan
Author: Thanchida Amornpitakwong

Revised: 1 Sep 2024
## Goal
Add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
## Milestone
| **Milestone** | **Description** | **Completion Date** |
|---------------------|---------------------|---------------------|
| **Implement poll model**       | Add an end date to polls      | 30 Aug 2024       |
| **Improve navigation**       | Allow users to open the website using the base URL     |    31 Aug 2024   |
| **Improve page layout** | Add a "Back to Index" button and display poll results in a table format | 31 Aug 2024|
| **Testing** | Write and run tests to ensure all features work as expected | 1 Sep 2024|


## Features
1. The user should access the website using the base URL.
2. Visitor should see the results of each poll.
3. The user should be allowed to vote only once.
4. The user should be able to view the status of each question (Open or Closed).
## Acceptance Criteria
1. **Access the website**
* **Given** user access the website using the base URL.
* **When** the homepage loads.
* **Then** user should be directed to index page.
2. **Viewing poll status**
* **Given** user is viewing the list of polls.
* **When** the polls are displayed.
* **Then** the status of each poll (Open or Close) should appear.
3. **Voting Restriction**
* **Given** user has already voted on a poll.
* **When** user attempt to vote again.
* **Then** system should prevent user from voting again.
