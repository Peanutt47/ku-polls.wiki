## Goal
The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

## Features
A poll has an end date. No voting is allowed after the end date.
Question has methods for is_published and can_vote with unit tests.
Improved Navigation: from any page a visitor can return to the polls list screen or view the results without voting.
The polls index allows visitors to navigate directly to the poll results page.
Improve formatting of the poll detail page and poll results page.
If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.
Sensitive configuration data is separated from code.
Automatic running of unit tests.
Automatic code coverage to measure how well unit tests cover the code.

## Milestone
1. User can't vote if poll is expired
2. Application can handle error and redirect
3. Application secure

## Tasks
All tasks were recorded on the [Task Board](https://github.com/users/Peanutt47/projects/1/views/4)