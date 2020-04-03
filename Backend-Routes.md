## HTML
* GET / StaticPagesController#root
* API Endpoints

## users
* GET /api/users/:id - returns the user's information
* EDIT /api/users/:id - edits a user's information
* POST /api/users - sign up

## session
* POST /api/session - log in
* DELETE /api/session - log out

## projects
* GET /api/projects - returns projects
* GET /api/project/:id - returns a project
* POST /api/project - creates a project
* PATCH /api/projects/:id - edit a project
* DELETE /api/projects/:id - remove a project

## tasks
* GET /api/tasks - returns tasks
* GET /api/task/:id - returns a task
* POST /api/task - creates a task
* PATCH /api/tasks/:id - edit a task
* DELETE /api/tasks/:id - remove a task

## teams
* GET /api/teams - returns teams
* GET /api/team/:id - returns a team
* POST /api/team - creates a team
* PATCH /api/team/:id - edit a team
* DELETE /api/team/:id - remove a team


## team members
* GET /api/:teamId/teammembers - returns team members
* GET /api/:teamId/teammembers/:teamMemberId - returns a team member
* POST /api/:teamId/teammembers - adds a team member
* DELETE /api/:teamId/teammembers/:teamMembersId - remove a team member