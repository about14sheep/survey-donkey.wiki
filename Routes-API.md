# Routes/API
Routes and API references

## Routes Reference
### Page Routes
| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | / | Splash page |
| GET | /dashboard | User Dashboard page |
| GET | /feed | Survey index page |
| GET | /survey-editor | Survey creation/edit/submit page |
| GET | /take-survey | Survey form page |
| GET | /login | Login form modal |
| GET | /sign-up | Sign-up form modal |

## API Reference
### Users

| Method | URL | Desc. |
|:------:|:---:| :----:|
| POST | /sign-up | Store user credentials |
| GET  | /users/:id | User details |
| PUT | /users/:id | Update user details |
| DELETE | /users/:id | Destroy user |
| GET | /user-notifications/:id | Notifications for user |

### Surveys (Generic)

| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | /surveys | Survey list |
| GET | /survey-results/:id | Survey results |
| POST | /surveys | Submit completed survey |

### Surveys (User)

| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | /users/:id/published-surveys* | Users published surveys/survey |
| GET | /users/:id/completed-surveys* | Surveys/survey User took |
| GET | /users/:id/draft-surveys* | Users saved survey drafts/draft |
| POST | /users/:id/draft-surveys | Create draft survey |
| POST | /users/:id/published-surveys/:id | Published drafted survey | 
| PATCH | /users/:id/draft-surveys/:id | Edit draft survey |
| DELETE | /users/:id/draft-surveys/:id | Destroy draft survey |
| DELETE | /users/:id/published-surveys/:id | Destroy published survey |
#### * _Route for singular survey appends (/:id) to URL_