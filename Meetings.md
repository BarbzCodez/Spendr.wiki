# Standup Meeting 1

2023-09-18
Sprint 1

Meeting duration: 1 hour

## Notes

We've agreed on having meetings every Monday at 3pm

Everyone on the team was present.

We discussed:

- Which project we were going to use.
- Agreed on doing a finance manager that allows you to split bills.
- The tech stack we are going to use.

## To do for next meeting

- Setup a discord.
- Work on the project proposal. (https://github.com/BarbzCodez/Spendr/issues/9)
- Start on the slides of the presentation.

# Standup Meeting 2

2023-09-25
Sprint 1

Meeting duration: 1 hour

## Assigning Duties

Barbara and Victoria are focusing on front end;
Mark is a full stack;
Ethan wants to do more backend;
Dan is full stack.

Assigned roles, see the sprint one hand in to see who took each role

Can use our weekly meetings to act as a check in. If something is going wrong we can adjust.
This means we can adjust based on the actual work flow.

Dan will make a empty file structure soon so that when we will start then merges will not make create conflicts

We will make the detailed system design soon to organized with the api requests 

- after we have a detailed plan we will start implementing code
- (https://github.com/BarbzCodez/Spendr/issues/8)
- (https://github.com/BarbzCodez/Spendr/issues/2)
- have a set of standards, once we set this follow it

When we encounter bugs make a separate PR/issue
2 approvals per PR

Use some kind of linter (prettier) will be used

## Presentation

Presentation takes 10 minutes, 1 member submits the slides

Presentation is on Tuesday Sept. 26

Went through the slides as a group

### Who will read what slides

- Dan: slides 1 - 3
- Victoria: slides 4 - 6
- Mark: slides 7 - 8
- Barbara: slides  - 10
- Ethan: slides 11 - 13

## TO-DO list

- Mark will upload the notes
- Victoria will add our logo to the slides and hand it in
- Upload slides to github
- Covert all our documents into a pdf

# Standup Meeting 3

2023-10-02
Sprint 2

Meeting duration: 1 hour

## Attendees

All group members

## Notes

Can start working on features now
Docker infrastructure set up
- (https://github.com/BarbzCodez/Spendr/issues/11)

test plan is short (still need to create infrastructure for testing locally)

- will need to eventually make tests work with the github actions and CI/CD

Assigning roles to each person

- backend developer
- frontend developer
- QA Analyst
- Security Analyst
- Backend Test Manager
- Database Administrator
- DevOps Manager

See test-plan for distribution of roles

We have 4 weeks to work on this sprint

Sprint 2 evaluation is due in 3 weeks, October 20th.

- Sprint 3 is 4 weeks
- large portion of the sprints are going to be done in sprint 2 and 3

Regression Tests (Need to run tests that are ran after ever feature is merged)

100% code coverage, need to cover the entirety of the typescript express.JS

Front end testing

- Cypress, swift
- stub the data and then click on things and verify that the front end flow is correct

Differentiated between front end and back end testing because the jobs are different enough

- Victoria gets front end testing manager

Discussion on padding and specific front end designs. Talked about which design was the nicest to look at.

- Used Figma to create front end prototype, designing for (https://github.com/BarbzCodez/Spendr/issues/22) and (https://github.com/BarbzCodez/Spendr/issues/21)
- Talked about colour choices
- dark mode only
- welcome page/sign up page
- Figma has a function to export code snippits. It can be jank though
- MaterialUI or charkha UI will probably be the react component libraries used

Some compiling problems

- some node library wasn't loading (ESLint wasn't working)
- Just run it twice

Sequence Diagram

- Mark can do it
- create flow of data through the core features
- sooner rather than later
- do all 5 sequence diagrams but do the first 3 first so people can get working on that

# Standup Meeting 4

2023-10-09
Sprint 2

Meeting duration: 1 hour

## Attendees

All group members

## Notes

User management feature. User authentication is done. Tokens are being passed to clients. Middle layer is authenticating those requests. Tests to cover them. 
- (https://github.com/BarbzCodez/Spendr/issues/20) 
- (https://github.com/BarbzCodez/Spendr/issues/18)

Prisma interface between sql and code. Simplifies the database management. Queries are in prisma. Diagram for db.
 - (https://github.com/BarbzCodez/Spendr/issues/29)

Separating work for drawing into designing it and creating a deliverable. Dan will draw the diagrams for the database/information flow. 
 - (https://github.com/BarbzCodez/Spendr/issues/29) 

PR up for frontend stuff. Victoria and Barb working on that. Working on user settings, wants api calls to do that. Setting up table for expenses history. Finishing before test on Thursday. 
 - (https://github.com/BarbzCodez/Spendr/issues/28) 
 - (https://github.com/BarbzCodez/Spendr/issues/27)
 - (https://github.com/BarbzCodez/Spendr/issues/26)

Users interface: {
name: string
security-question: string
security-answer: string
token: string
}
Should we transfer the token to the front end or should we hold it in the middle layer because it does not need to be rendered in the front end.
API is going to be simple enough that it should be very easy understand to know what is going on or which calls are going to return what. Should describe the API enough that the backend and the front end can communicate even if they get out of sync. Reduce the amount of double work and work doubling back we have to do.
API documentation file in the repo. Chuck API documentation in architecture.

Comments on functions. Defining expected behavior of functions so that people know when they call it what are the endpoints that they touch as well as the input and the output of the headers. Comments above functions. Keep this consistent and always comment function headers. JSdoc syntax, extracts all @ params to a html doc. Make sure that PR reviews point out lacks of documentation.

This week completing frontend, CI/CD (backend only). Try to complete this week if possible. Give a buffer of a few days (or a week) before its done. (https://github.com/BarbzCodez/Spendr/issues/12)

PR merges done by Monday (Oct. 16).

# Standup Meeting 5

2023-10-16
Sprint 2

Meeting duration: 1 hour

## Attendees

All group members

## Notes

- Ethan finished the express logging and prisma model for our database for all features. (https://github.com/BarbzCodez/Spendr/issues/14)
- Barbara got the initial UI for viewing the expenses and user settings, and is now working on integrating user settings UI with the Express API. 
   - Change Username, Password and Delete account (https://github.com/BarbzCodez/Spendr/issues/23)
   - History List (Just UI): (https://github.com/BarbzCodez/Spendr/issues/27)
- Daniel finished express API for auth and expenses with full code coverage, fixed the docker issues, created CI workflow, and sequence diagrams. 
   - System Design: (https://github.com/BarbzCodez/Spendr/issues/8)
   - CI setup: (https://github.com/BarbzCodez/Spendr/issues/12)
   - Filtering: (https://github.com/BarbzCodez/Spendr/issues/25)
   - Expenses API: (https://github.com/BarbzCodez/Spendr/issues/52) 
- Victoria finished registration, login, logout in the frontend with full integration, and is now working on the Expenses UI and integration (add, edit, delete, list). 
   - Login: (https://github.com/BarbzCodez/Spendr/issues/21) 
   - Expense History List: (https://github.com/BarbzCodez/Spendr/issues/27)
   - Expense History: (https://github.com/BarbzCodez/Spendr/issues/28)
   - Add Expense: (https://github.com/BarbzCodez/Spendr/issues/26) 
   - Edit Expense: (https://github.com/BarbzCodez/Spendr/issues/60) 
   - Delete Expense: (https://github.com/BarbzCodez/Spendr/issues/61)
- Mark is working on CD workflow to automatically build and publish the Docker images to Docker Hub with GitHub Actions- needs to get the secrets from GitHub (https://github.com/BarbzCodez/Spendr/issues/12)

- Need to add a feature, will likely need to add a user story to get full marks
- Don't need 5 users per feature, so we only have to make a subset of the user stories implemented

- Discussed the rubric

- Need to add the meeting notes to github wiki as well as have it in the repo

- "0.5 Meet at least two time and 0.25 for each. have a wiki page about meeting minutes and document the summary in corresponding github issues."
  - do we need to link issues to the meetings?
  - Reference github issues in the wiki

- When should Dan review on the expenses PR?
  - Had to wait to work on it because of overlapping work in the PRs (https://github.com/BarbzCodez/Spendr/issues/26) (https://github.com/BarbzCodez/Spendr/issues/60) (https://github.com/BarbzCodez/Spendr/issues/61)
  - Since Barbara and Victoria are working on separate things now they can work efficiently

# Standup Meeting 6

2023-10-23
Sprint 3

Meeting duration: 2 hour

## Attendees

All group members

## Notes

Updates:

- Dan
  - Made two new endpoints for accessing it separately
    - (<https://github.com/BarbzCodez/Spendr/issues/52>)
  - presentation for friday
- Victoria
  - Cleaned up front end
    - Made the colors to be by default on dark more
    - Date added to expense dialog
  - Made a Analytics UI
- Ethan
  - Finished up the prisma
    - (<https://github.com/BarbzCodez/Spendr/issues/29>)
  - fixed the middle ware logging bug pop up
  - May have to change the testing because it cant go through the pipeline
  - Changing to Morgan, dont have to test it because it is considered middle ware
- Mark
  - CD pipeline is completed, PR is up
    - (<https://github.com/BarbzCodez/Spendr/issues/100>)
  - Starting working on the budget api
- Barbra
  - Cleaned up front end
    - Made the colors to be by default on dark more
    - Date added to expense dialog
    - (<https://github.com/BarbzCodez/Spendr/issues/23>)
  - Made a Analytics UI

Discussion on which user stories we need/want to have for sprint 3.

- we want to have something flashy but not too much work on our end
- deleting budget notification
- may need to remove the category for budget, or change it to not be the current enum. Rather monthly, weekly, and annual
- backend fill out data automatically based on monthly weekly, and annual
- A user can set up a total of 3 budgets, monthly, weekly, and annual budgets
  - They can put it in a weekly budget, then it would go into the annual and monthly budget.
  - We can just say that they dont choose which budget it goes into. Can just go into all of them
  - Dan picturing budgets: You can add a budget for every month, everytime you add an entertainment expense it adds it to that budget
  - If you have 20 budget it will have a lot of fetches and calls between the front and backend.
  - Settled on having categories and date length (only during creation)
    - wont be influeced or changed by other budgets. Each budgets are siloed
- May have to re-write user categories with budgets. Change the categories and weekly, monthly, and annual for each budget separately, but on the same budget.
- Expenses will automatically go into the budget of the same category

Analytics

- Would want to show all expenses for the last 30 days.
  - May not be any different that the original user story which is visualizing expenses
  - first user story shows expenses regardless for a certain time period
- Does not make a ton of difference if the time range was determined by the user, and if it was preset
- User stories overlap a tiny bit, rephrasing the stories to better reflect what we are working on
- Have a drop down of months with 2 plots on the graphs that visualize those two months
  - alerts are monthly based and show up when you select that month. Gives comparisons between the two months
  - This month and one you can choose to compare to
  - cautious about the framing and which time come first
- Alerts are just saying its up or down visually. Display the numbers.
- Difference between stories, one is a bar graph, one is a time plot, one is the text
- If we need to customize the response on the backend then it could need a lot of work and back and forth
  - Return each day of the month, squash together all of the expenses together
  - endpoint total daily expenses
    - send two dates
    - send a category (or list of categories)
    - returns total amount of spending for everyday between those two days, daily time resolution

Expense Analytics user categories (1-4)
1.

- for current month, same as 2 but for current month
- 1st of month to whatever date it is
- If its oct. 2 then it returns oct 1 and 2

2.

- Compare completed months
- Have two months side by side that you can compare
- time plot, comparing two different month graphs

3.

- bar graph, breaks down the expenses by categories
- Nothing to do with specific days, its about categories

4.

- text based percentage difference
- same component/page as #2

API: start date, end date, return daily expenses (No categories)
In the middle layer sum the daily expenses and divide by number of days
API: start date, end date, return expenses per category over whole time frame

Group splitting:
We need to have users have to have the app to be added to the group budget

- each user has to add themselves as paid
- No editing of expense

# Standup Meeting 7

2023-10-30
Sprint 3

Meeting duration: 1 hour

## Attendees

All group members

## Notes

Updates:

Dan:

- Created the api endpoints for creating and fetching budgets
  - (<https://github.com/BarbzCodez/Spendr/issues/107>)
  - (<https://github.com/BarbzCodez/Spendr/issues/79>)
- merged

Victoria:

- adding the option for users to add their own date for expense
  - (https://github.com/BarbzCodez/Spendr/issues/107)
- made colour scheme consistent
  - top two merged
  - (<https://github.com/BarbzCodez/Spendr/issue/95>)
- Analytics UI
  - not merged yet
  - (<https://github.com/BarbzCodez/Spendr/issues/136>)

Barbra:

- Hiding the expense table
- Opened a PR for budgets UI
  - Whole UI for budgets, and middleware connecting with the budget API
  - (<https://github.com/BarbzCodez/Spendr/issues/107>)
- Documentation
- Updated Migration PR
- Planning on doing the group split this week
  - Victoria can pick up group split if it becomes too much

Mark:

- Deleting budget api endpoint
  - (<https://github.com/BarbzCodez/Spendr/issues/107>)
- Updating documentation

Ethan:

- Morgan logging done and merged
  - 400, 500 responses are split
  - 200 are logged as well
    - ends up in user logs
  - (<https://github.com/BarbzCodez/Spendr/issues/107>)

- Mark will check out Ethan's PR.

Presentation:

- Slides need about an hour of touch up
- Will organize who will take which slides
  - Victoria will take the intro slides
- Start with introduction to the concept
  - lead into examples with mongoose and prisma
- Intro: Victoria
- Prisma: Ethan
- Why use it
- JS vs TS
- Mongoose
- How to add to project: Mark
- last few slides: Mark

1 minute per slide maximum (little over)

# Standup Meeting 8

2023-11-06
Sprint 3

Meeting duration: 1 hour

## Attendees

All group members

## Notes

Updates:

Mark:

- Edit and Delete budget endpoints created
  - (https://github.com/BarbzCodez/Spendr/issues/30)
- total expenses endpoint created
  - (https://github.com/BarbzCodez/Spendr/issues/102)
- Some QA + bug fixing on Barbra's branch
- Cleaning up some documentation
- May take over Ethan's branch

Victoria:

- Finished the UI in analytics
  - (https://github.com/BarbzCodez/Spendr/issues/37)
  - (https://github.com/BarbzCodez/Spendr/issues/36)
- Waiting for the endpoints
  - One in review
- Going to work on the homepage while the endpoints are being finished

Barbara:

- Group expenses
  - Hoping to finish today/tomorrow
  - (https://github.com/BarbzCodez/Spendr/issues/30)

Dan:

- created group expenses endpoints
- (https://github.com/BarbzCodez/Spendr/issues/120)
- (https://github.com/BarbzCodez/Spendr/issues/40)
- Editing and deleting
  - going to leave it as a UI quirk
- Integration tests left to do
- Going to work on integration tests
  - (https://github.com/BarbzCodez/Spendr/issues/109)

Ethan:

- Busy previous week

Going over evaluation of other groups presentations

Can move acceptance steps to a separate markdown file to go through when grading.

# Standup Meeting 9

2023-11-13
Sprint 3

Meeting duration: 1 hour

## Attendees

All group members

## Updates

Dan:

- Wrote all 10-integration test pr up and merged on the discussion
  - [Integration Test PR](https://github.com/BarbzCodez/Spendr/pull/136)
  - Ready to be merged
  - [Integration Testing #109](https://github.com/BarbzCodez/Spendr/issues/109)
- [Fix analytics endpoints](https://github.com/BarbzCodez/Spendr/pull/135)
- Added the receipt image parsing
  - [Receipt Parsing PR](https://github.com/BarbzCodez/Spendr/pull/130)
  - [Receipt Image Recognition #129](https://github.com/BarbzCodez/Spendr/issues/129)

Victoria:

- PR is up to hookup analytics
  - [Analytics Hookup PR](https://github.com/BarbzCodez/Spendr/pull/139)
  - [Analytics Dashboard UI #36](https://github.com/BarbzCodez/Spendr/issues/36)
  - [Spending Time frame Comparison UI #37](https://github.com/BarbzCodez/Spendr/issues/37)

  - UI was merged last week for analytics, while waiting for endpoint to be merged
  - Issues with axios, Mark needed to change that some calls

Barbara:

- Group split pr is up, waiting for review, addressed comments
  - [Group Expense PR](https://github.com/BarbzCodez/Spendr/pull/131)
  - [Group Expense UI #41](https://github.com/BarbzCodez/Spendr/issues/41)
  - [Viewing and Managing Group Expenses #42](https://github.com/BarbzCodez/Spendr/issues/42)
- Home page UI was merged (no api needed)
  - [Homepage UI PR](https://github.com/BarbzCodez/Spendr/pull/133)
  - [Home Page UI #132](https://github.com/BarbzCodez/Spendr/issues/132)
  - working on a screen little bug on Homepage UI
    - [Fix Bug PR](https://github.com/BarbzCodez/Spendr/pull/140)
- Going to work on cleaning frontend and JSDocs

Mark:

- Finished tasks API tasks
- Made changes that Victoria needed
  - [Category url](https://github.com/BarbzCodez/Spendr/pull/138)
  - [Total Expense](https://github.com/BarbzCodez/Spendr/pull/137)

Ethan:

- Worked endpoint for total expenses and each category and test cases for it
  - [API total expense](https://github.com/BarbzCodez/Spendr/pull/134)
  - [Total monthly expenses for each category endpoint #103](https://github.com/BarbzCodez/Spendr/pull/103)

## Notes

- Victoria and Barbara will work on the final presentation
  - Mark will take load testing from Barbara
- Meeting with Cody at 1pm this Friday or earlier if we finish early

## To finish this sprint we need to

- Merge Group Split - Barbara
- Merge Analytics Hookup - Victoria
- Double check that we are over 10 unit tests per feature – Dan
- Add a file for acceptance test - Ethan / Mark

# Standup Meeting 10

2023-11-20
Sprint 4

Meeting duration: 1 hour

## Attendees

All group members

## Updates

Dan:

- Hooked up SonarCloud for continuous integration
  - [Security Analysis #16](https://github.com/BarbzCodez/Spendr/issues/16)
- This week Dan is going to work on:
  - Create docs + content for the presentation

Victoria:

- Initial Front End Technical Cleanup
  - [Front End Cleanup part 2 #143](https://github.com/BarbzCodez/Spendr/issues/143)
- This week Victoria is going to work on:
  - Cleanup front end UI so it looks nicer for the presentation
  - Work on the slides for the presentation

Barbara:

- Initial Front end Cleanup
  - [Front End Cleanup part 1 #142](https://github.com/BarbzCodez/Spendr/issues/142)
- Helped Dan with security analysis because I was the repo owner
- Clean code smells from sonar cube
  - [Clean Code Smells from SonarCloud #152](https://github.com/BarbzCodez/Spendr/issues/152)
  - Waiting for the SonarCloud to be merged so that it can run on my branch
- This week Barbara is going to work on:
  - Work on the slides for the presentation
  - Want to implement reset passwords before the end of the sprint

Mark:

- This week Mark is going to work on:
  - Load Testing Hookup
  - [Load testing #17](https://github.com/BarbzCodez/Spendr/issues/17)

Ethan:

- Finished writing acceptance tests

## Notes

- Do the presentation with Christmas themed
  - Victoria starting on the slides
- Dan is going to start on the content for the presentation in the next couples days
- We are all wearing turtle necks for the presentation

# Standup Meeting 11

2023-11-27
Sprint 4

Meeting duration: 1 hour

## Attendees

All group members

## Updates

Dan:

- Fixed small issues for sonar cloud
  - [Security Analysis #16](https://github.com/BarbzCodez/Spendr/issues/16)
- Worked on most of the presentation outline
- This week Dan is going to work on:
  - Finishing the release summary
  - Finishing up the presentation

Victoria:

- Finished Front End Enhancements
  - [Front End Enhancements #156](https://github.com/BarbzCodez/Spendr/issues/156)
- Worked on recordings for the presentation
- This week Victoria is going to work on:
  - Finishing up the presentation

Barbara:

- Finished Code Smells from early SonarCloud Issues
  - [Clean Code Smells from SonarCloud #152](https://github.com/BarbzCodez/Spendr/issues/152)
- Started the Release Summary for the final deliverable
  - [Deliverable for the course project #160](https://github.com/BarbzCodez/Spendr/issues/160)
- This week Barbara is going to work on:
  - Work on the slides for the presentation
  - Finishing the release summary

Mark:

- Working on Load Testing
  - [Load testing #17](https://github.com/BarbzCodez/Spendr/issues/17)
  - PR is Up
- This week Mark is going to work on:
  - Finishing the release summary
  - Finishing up the presentation

Ethan:

- This week Ethan is going to work on:
  - Finishing up the presentation

## Notes

- The final release
  - For the user manual, do we want o rephrase the acceptance test a bit?
  - Where is the docker image?
  - What are the 5 most important files of our repo? Do we wanna do like docker, one front end, one api, one ci/cd, and prisma schema?
  - Which unit tests are the most important?
  - Which integration tests are the most important?
  - Which acceptance tests are the most important?
- We decided to split up the tasks on the release summary

- We worked on finishing and splitting the presentation points
- Finish the slides by tomorrow Nov 28


