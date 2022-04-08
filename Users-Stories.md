## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to create an account for the website through a sign-up form 

Acceptance Criteria:
- When the new user is on the /signup page:
   - A Sign-Up button is displayed on the navigation bar (only when not logged in)
   - Upon clicking the “Sign Up” button, the user is redirected to a form for the user to enter their credentials and with appropriate validations
   - The form details should have the following input fields:
      - Full Name
      - Username
      - Email
      - Password
      - Confirmed Password
   - Invalid data is as follows :
      - Email that is already registered
      - Empty boxes
      - Password and confirmed password do not match
   - Once the appropriate validations have been met, user can submit form  by clicking the Submit button, creating a new user profile in database
   - By clicking on the Submit button and confirmation that the user’s account has been created, the user is redirected to the home page
- When invalid data is entered on the sign-up form:
   - An error message is displayed for the user that indicates which fields are invalid

### Log In 

- As a registered and authorized user, I can log into my account, so I can access the features of Duckit List.

Acceptance Criteria:
- When on the /login page:
   - A Log-In button is displayed on the navbar for users to log-in (only when not logged in)
   - Upon clicking the “Log In” button, the user is redirected to a form for the user to enter their credentials and with appropriate validations
   - The form details should have the following input fields:
      - Email
      - Password
   - Invalid data is as follows :
      - Email that is already registered
      - Empty boxes
      - Password is incorrect
   - Once the appropriate validations have been met, the logged in user is redirected to the home page
- When I enter invalid data on the log-in form
   - A message will be displayed, informing me of the validations that failed to pass
 
### Log Out

- As a logged-in user, I want to be able to easily sign out so that others cannot access my account or make changes from my user profile.

Acceptance Criteria:
- When logged in, there is a button always visible from every page that I can click and that will log me out. Upon clicking the button, I am redirected to the splash page

### Demo User

- As an unregistered and unauthorized user, I would like to visit the website as a demo user, so I have access to the same features of a registered user without signing up or logging in

Acceptance Criteria:
- Under the sign-up and login pages, there is a Demo User button that allows access to the site, as a regular registered user, without having to enter any credentials 

## Tasks

### Create Tasks
- As a logged in user I should be able to create a new task on my Duckit List, so that I can make a task for a goal, dream, to-do, etc.

Acceptance Criteria:
- A create task button will be available on the navbar(only when logged in) 
- Upon clicking the button, a task form appears to enter a user’s task
- The form will have the following input fields:
   - Task description
   - Timeframe
   - Expected Cost
   - category
- User can submit task form using a submit button and the created task will show within the task list in descending order 
- A description must be entered for a task to be added to a list (category/timeframe/cost is optional)
- If the description form is not filled out, an error message will be displayed notifying the user to complete the textarea before submission  
- Once the appropriate validations have been met, the created task will be added to the “Incomplete” list and an empty checkbox displayed (until task is complete)

### Read Tasks

- As a logged in user, I should be able to view all tasks on my Duckit List and accomplished tasks of other users on the homepage, so I can view a user’s achieved tasks 

Acceptance Criteria:
- User should be logged in (only accepted users can view tasks)
- The list of tasks should be easy to read and tell apart from one another
- Each task should be clickable and have a task summary menu on the side

### Update Tasks

- As a logged in user, I should be able to edit my own task, so I can update or change any task information

Acceptance Criteria:
- An edit button will only be available for the logged in user who posted the task
- An edit button will be displayed on the right hand corner on the specific task the user wants to edit
- Once the user has clicked on the edit button, the user will be redirected to the task edit form
- The form should have the user’s pre-populated information 
- Only the user who posted the task can edit their:
   - Task description (required)
   - Time frame 
   - Expected Cost
   - Category 
   - If completed 
- A submit button will be displayed on the right hand corner of the task form
- A cancel button with displayed next to the submit button 
- Upon clicking the submit button, the task will update with the provided edits
- Only Task description and if completed is required, cost, category, and time frame are optional

### Delete Tasks

- As a logged in user, I can delete any tasks that I own, so that I can remove tasks that I no longer want to have

Acceptance Criteria:
- The delete button will be displayed only to the logged in user who owns the task 
- The delete button is displayed on the right hand corner of the task 
- A cancel button is displayed next to the delete button
- Once the user has clicked on the delete button, a modal will appear to confirm if the user wants to delete the task
- The deleted task will be removed from the user’s Duckit List

## Lists

### Create List

- As a logged in user, I would like to create a Duckit List, so that I can share my Duckit List with other users on the platform.

Acceptance Criteria:
- A button should exist on the home page, which allows the user to create a new Duckit List
- Once the button is clicked, the user will be redirected to a create Duckit form that will ask for the follow:
   - Title
   - Description
-If any of the fields are invalid or missing, an error message will be shown notifying the user what needs to be corrected 
- The submitted Duckit List will be displayed under the  “Incompleted ” tab

### View List

- As a logged in user, I can view a Duckit List on the homepage and other user’s  completed tasks, so I can see look at my Duckit List

Acceptance Criteria:
- User must be logged in
- User can view other people’s completed items on the homepage
- Users can see the number of likes and comments on a particular post 
- There will exist a button to take the user to their own list to make a task on the nav bar
- When the button is clicked, the users will be able to view the tasks they have made or create new ones

### Update List

- The user can update their tasks and change certain information about their tasks

Acceptance Criteria:
- The user must be logged in
- When the user navigates to their tasks, they will see a button on the side of each task to edit the task
- When the button is pressed, it will pull up the form with the information provided from the task and give the option of changing the fields before submitting

### Delete List

- A user will be able to delete certain tasks 

Acceptance Criteria:
- The user must be logged in
- When the user navigates to their list, there will exist a button right next to the edit button that the user can press to delete the task 

## Task Summary

### Create task summary

- A create task button on the task list page will have the form to create a task with description(require) and will also include sections for(optional):
   - Expected time frame
   - Category 
   - Expected cost
- A user can choose to cancel the form if they decide they do not want to add a task and its summaries

Acceptance Criteria:
- A user must be logged in to create a task and its summary, the task description must be filled out but the category, expected time frame, and expected cost is optional
- A error message will be thrown if a task description isn’t filled when form is submitted
- The form will be on the same page as the task list and will be submittable within the list
- When submit the form, you’ll see an updated task list with the task you have added 

### Read task summary

- Logged in users on the same page of the task list, can view a summary of their task  when a specific task is clicked on, they can view: 
   - Task description
   - Expected time frame
   - Task category 
   - Expected cost
   - incomplete/complete (default incomplete)
- A menu to the side of the task list will appear which hold the summary for a specific task

Acceptance Criteria:
- A logged in user must click on the specific task for that task summary menu to appear on the side of their task list which users can view
   - Task description
   - Expected time frame
   - Task category 
   - Expected cost
   - incomplete/complete (default incomplete)
- The menu should have the task summary spaced out on top of each other and easy to read and differentiate

### Update task summary

- A user can use an edit button for their specific task to update the:
   - Expected time frame
   - Task description
   - Category 
   - Expected cost
   - Is completed  
- Is completed will be set to false on default but can be updated to true upon completion of task and will move task to a completed task list
- A user can choose to cancel the update form with the cancel button next to the update button and keep the task summary the same as it was before an update was attempted
- When a task is completed the user can add images  that relates to the completion of their task with an add image button

 Acceptance Criteria:
- When the edit button is clicked A logged in user can choose to edit the:
   - Expected time frame
   - Task description
   - Category 
   - Expected cost
   - Is completed
- The task description cannot be left blank and an error will throw if they try to submit the update without it
- Expected time frame, category, and expected cost are optional fields which can be left empty and submitted
- A task must be completed to add images

### Delete task summary

- When a user edits a task they can choose to remove the category, timeframe, cost, images(if completed task) with the edit button
- A user can also choose to delete the task entirely with a delete button in the nav bar
- A user can also cancel their delete request on the same tab that appears to confirm a delete request
- When deleting a task, all the task summaries are also deleted

Acceptance Criteria:
- The user must be logged in
- A user can choose to delete the task entirely, or just remove a category, time frame, and/or cost with the edit button
- The user must complete the deletion by clicking the submit delete button on a confirmation tab

## Search

- As a logged in user, I want to be able to search the Duckit List site, so that I can find a particular list or task sorted by category

Acceptance Criteria:
- There is a search field present in all pages that allows the user to enter category or keywords
- Search should be case insensitive and dynamic
