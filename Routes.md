# Routes
Routes and API reference

****
## Page Routes

* GET /
  * Splash

* GET /dashboard
  * User Dashboard page

* GET /feed
  * Survey Index

* GET /survey-editor
  * Survey creation/edit/submit

* GET /take-survey
  * Survey form

* GET /login
  * login form

* GET /sign-up
  * sign-up Form

****
## User Routes

* POST /sign-up
  * store user credentials

* API GET /users/:id
  * user details

* API PUT /users/:id
  * update user details

* API DELETE /users/:id
  * destroy user

* API GET /user-notifications/:id
  * notifications per user

****
## Survey Routes(Generic)

* API GET /surveys
   *  Survey list

* API GET /survey-results/:id
   * Survey results

* API POST /surveys
   * Submit completed survey

****
## Survey Routes (User)

* API GET /users/:id/published-surveys
   * Users published surveys
   * (+ /:id) for singular survey

* API GET /users/:id/completed-surveys
   * Surveys User took
   * (+ /:id) for singular survey

* API GET /users/:id/draft-surveys
   * Users saved survey drafts
   * (+ /:id) for singular survey

* API POST /users/:id/draft-surveys
   * Create draft survey
* API POST /users/:id/published-surveys/:id
   * Published drafted survey 

* API PATCH /users/:id/draft-surveys/:id
   * Edit draft survey

* API DELETE /users/:id/draft-surveys/:id
   * Destroy draft survey

* API DELETE /users/:id/published-surveys/:id
   * Destroy published survey