## Goal
The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

## Features
1. A poll has an end date. No voting is allowed after the end date.
2. Question has methods for is_published and can_vote with unit tests.
3. Improved Navigation: from any page a visitor can return to the polls list screen or view the results without voting.
4. The polls index allows visitors to navigate directly to the poll results page.
5. Improve formatting of the poll detail page and poll results page.
6. If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.
7. Sensitive configuration data is separated from code.
8. Automatic running of unit tests.
9. Automatic code coverage to measure how well unit tests cover the code.

## Milestone
1. User can't vote if poll is expired
2. Application can handle error and redirect
3. Application secure

## Tasks
All tasks were recorded on the [Task Board](https://github.com/users/Peanutt47/projects/1/views/4)