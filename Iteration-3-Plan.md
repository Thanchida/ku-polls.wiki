# KU POLLS Iteration 1 Plan
Author: Thanchida Amornpitakwong

Revised: 7 sep 2024
## Goal
Implement user authentication for login and logout, and develop a voting system that allows each user to vote once per question and change their vote until the question’s end date.
## Milestone
| **Milestone** | **Description** | **Completion Date** |
|---------------------|---------------------|---------------------|
| **Implement user authentication**       | Create login page       | 3 Sep 2024       |
| **Implement voting function**       | Add functionality to allow users to vote once, change their choice, and display previous choices      |    4 Aug 2024   |
| **Testing** | Write and run tests to check that every feature is work perfectly | 8 Sep 2024|


## Features
1. Users must log in before they can vote.
2. Each user is allowed to vote only once per question.
3. Users can change their vote anytime before the question's end date.
4. Visitors should view the results for each question.

## Acceptance Criteria
1. **Display A list of poll question**
* **Given** user open the polls page.
* **When** the page loads.
* **Then** display a list of available poll questions.
2. **Voting**
* **Given** user already login and select a poll question.
* **When** user select a choice and submit their vote.
* **Then** the vote is recorded and update the total vote for this question.
3. **Changing Choice**
* **Given** user already vote and want to change a choice.
* **When** user select a new choice and submit their vote.
* **Then** the vote is recorded and update the total vote for this question.
