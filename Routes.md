### Routes

General Routes Overview

* Root
  * App
    * NavBar
    * (main components)
    * Footer


Main Components

* GET /
  * Splash

* GET /login
  * login form

* GET /sign-up
  * sign-up Form
* POST /sign-up
  * user credentials

* GET /users/:id
* PUT /users/:id
* DELETE /users/:id

* GET /feed
  * Survey Index

* GET /user-notifications/:id
  * Icon

* DELETE /users/:id/published-surveys/:id
* DELETE /users/:id/uncompleted-surveys/:id

* GET /dashboard
  * GET /users/:id/published-surveys
      * GET /survey-results/:id
  * GET /users/:id/completed-surveys
      * GET /survey-results/:id
  * GET /users/:id/uncompleted-surveys
      * GET /survey-editor/:id

* GET /survey-results/:id

* GET /take-survey/:id
   * POST /submit/:id

* GET /new-survey-modal
   * Survey Name Form

* GET /survey-editor
* POST /unfinished-survey
* PATCH /edit-unfinished-survey
* POST /submit-survey
