# Task

A task is marked as Ready when it has been completed, and Done at the bi-weekly standup.

# Story

## Definition of Ready (DoR)
* estimated - must have been estimated in terms of story points and billable hours
* criteria - must have unambiguous acceptance criteria that cover all use cases
* ordered - must have been assigned a position within the backlog
* documented - must have any additional resources attached, such as wireframes or mockups
* achievable - must be able to be completed in one sprint, otherwise must be broken down

## Definition of Done (DoD)
* document - all new code is documented sufficiently (JavaDoc for classes and methods, excluding getters and setters).
* acceptance - all unit tests must pass (including old ones).
* meets criteria - all acceptance criteria have been manually tested.
* regression - no added features break the current system.
* deployment - any relevant build or deployment script has been updated.
* pulled from dev - the most recent commits in dev must be present in the story branch.
* merge request - a merge request has been submitted by the pair that worked on the story.
* pair review - the added functionality/code has been formally reviewed by another pair (examining code quality, functionality and testing). When reviewing, the reviewers should write down their notes on the merge request.
* merged to dev - before a story is marked as done, the merge request must be accepted.

# Sprint

## Definition of Done (DoD)
* deployed - all code has built and deployed successfully in a production environment
* smoke test - relevant functionality has been tested on using production data
* tagged - the final commit for the sprint must be tagged on GitLab with the format “sprint_X.Y”, where X is the sprint number and Y is the release number (for modifications before the deadline).
* review - product owner has reviewed the whole of the release