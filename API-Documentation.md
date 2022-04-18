API Routes

This web app uses the following API routes to dynamically update the page while the user navigates the site.

## Lists
* A logged in user can edit a list, updating them to the list without causing a refresh/redirect

    * PUT /lists/edit/:id

* A logged in user can delete a list, removing them the list without causing a refresh/redirect

    * DELETE /lists/:id

## Tasks

* A logged in user can edit a task, adding them to the list without causing a refresh/redirect

    * PUT /lists

* A logged in user can delete a task, removing them the task without causing a refresh/redirect

    * DELETE /lists

## Search Bar
* A logged in user can search categories 

    * POST /search/:query
<!--
## Comments on a Task

* A logged in user can create their own comments, adding it to the list of created comments without causing a refresh/redirect

    * POST /api/comments (quacks would be our name)

* A logged in user may update their own comments, updating it from the list of visible comments without causing a refresh/redirect

    * PATCH /api/comments/:id

* A logged in user may delete their own comments, removing it from the list of visible comments without causing a refresh/redirect


    *  DELETE /api/comments/:id

## Likes on a Task

* A logged in user can like a task, adding them to the task without causing a refresh/redirect


    * POST  /api/likes/tasks/:id 
 
* A logged in user can remove their like from a comment, removing them from the comment without causing a refresh/redirect


    * DELETE  /api/likes/tasks/:id

## Follows

* A logged in user can see the Duckit List of who they are following without refreshing/redirecting from the page 


    * GET /api/follows (waddle?)

* A logged in user can follow/unfollow who they want, adding the user to follows without refreshing/redirecting from the page 


    * POST /api/follows  (waddle?)


* A logged in user can check if they are following a particular user, without  refreshing/redirecting from the page 


    * POST /api/follows/tailed
-->