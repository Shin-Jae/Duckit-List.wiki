## NavBar
A navbar is displayed across the upper portion in each page with links to:
- ```GET /```
- ```GET /users/signup```
- ```GET /users/login```
- ```GET /users/logout```
- ```GET /tasks/new```
- ```GET /search/:query```

## Log-In Page
This page displays a log-in form 

Route to page:
- ```GET /users/login```
- ```GET /users/demo```

Routes from page:
- ```POST /users/login```
- ```POST /users/demo```

## Sign-Up Page
This page displays a sign-up form 

Route to page:
- ```GET /users/signup```

Routes from page:
- ```POST /users/signup```

## Home Page
This page displays a sign-up form 

Route to page:
- ```GET / ```

Routes from page:
- ```GET /tasks/:id```
- ```POST /comments/:id```
- ```DELETE /comments/:id```
- ```POST /likes```
- ```DELETE /likes/:id```

API Routes:
- ```POST /api/likes```
- ```DELETE /api/likes/:id```

## Task Page
This page displays all tasks

Route to page: 
- ```GET /tasks/:id```

Routes from page:
- ```PATCH /tasks/:id```
- ```DELETE /tasks/:id```

## Create Task Page
This page displays a form(or potentially a modal) to create a task

Route to page: 
- ```GET /tasks/new```

Routes from page:
- ```POST /tasks/new```

## Edit Task Page
This page displays the edit form for the user’s task 

Route to page: 
- ```GET /tasks/:id/edit```

Routes from page:
- ```POST /lists/:id/edit```

## Edit List Page
This page displays the edit form for the user’s list 

Route to page: 
- ```GET /lists/:id/edit```

Routes from page:
- ```POST /lists/:id/edit```

## Search Results Page
This page displays the searched results from search queries made by the user

Route to page:
- ```GET /search/:wordsearch```

