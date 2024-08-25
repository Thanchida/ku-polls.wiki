# KU POLLS Iteration 1 Plan
Author: Thanchida Amornpitakwong

Revised: 25 Aug 2024
## Goal
Create a polls app by following the Django tutorial. This app will allow users to select a question to vote on from a list of questions and view the total vote results.
## Milestone
| **Milestone** | **Description** | **Completion Date** |
|---------------------|---------------------|---------------------|
| **Setup**       | Create the Django project       | 21 Aug 2024       |
| **Implement poll model**       | Implement poll model and apply database migration       |    21 Aug 2024   |
| **Setup admin** | Apply Django admin to manage question and choice | 21 Aug 2024|
| **Implement poll views**        | Implement poll view and create templates to display question and choice       | 24 Aug 2024       |
| **Testing** | Write and run tests to check that every feature is work perfectly | 24 Aug 2024|


## Features
1. Display a list of poll questions with multiple choices.
2. Visiter should select a poll question and select (“vote”) for a choice. The vote is added to the total for that choice.
3. Visitor should see total votes for each choice in a poll.
4. Each poll has a publication date (start date) & is visible only on or after this date.
5. Poll questions and choices should be added or changed using the admin interface.
## Acceptance Criteria
1. **Display A list of poll question**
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
