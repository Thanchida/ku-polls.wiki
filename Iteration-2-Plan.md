# KU POLLS Iteration 2 Plan
Author: Thanchida Amornpitakwong

Revised: 1 Sep 2024
## Goal
Add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
## Milestone
| **Milestone** | **Description** | **Completion Date** |
|---------------------|---------------------|---------------------|
| **Implement poll model**       | Add end date to polls      | 30 Aug 2024       |
| **Improve navigation**       | User can open website by use base URL of the web site      |    31 Aug 2024   |
| **Improve page layout** | Add 'back to index page' button and improve result page by show a result in table form | 31 Aug 2024|
| **Testing** | Write and run tests to check that every feature is work perfectly | 1 Sep 2024|


## Features
1. The user should access the website using the base URL.
2. Visitor should see the results of each poll.
3. The user should be allowed to vote only once.
4. The user should be able to view the status of each question (Open or Closed).
## Acceptance Criteria
1. **Access the website by using the base URL**
* **Given** user open the polls page.
* **When** the page loads.
* **Then** display a list of available poll questions.
2. **Voting**
* **Given** use select a poll question.
* **When** user select a choice and submit their vote.
* **Then** the vote is recorded and update the total vote for this question.
3. **Voting results**
* **Given** user has already submitted their vote.
* **When** the results page loads.
* **Then** display the total vote of each choice.
