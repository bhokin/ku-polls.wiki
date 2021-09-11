## Goal 
The objective of this iteration is to improve the navigation and page layout, and add an end date for voting on a poll.
Another objective is to externalize configuration data for security and portability.

## Features 
1. Visitors can vote only available poll questions that are in the polling period.
2. Visitors can't view and vote on the unpublished poll questions.
3. If visitors navigate to the polls detail page for the unpublished poll questions, they will be redirected to the polls index page.

## Acceptance Criteria
1. All unit tests pass.
2. Polls can be voted only when the polling period.
3. Polls can't be voted when unpublished poll.