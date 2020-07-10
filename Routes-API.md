# Routes/API
Routes and API references

## Routes Reference
### Page Routes
| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | / | Splash page |
| GET | /dashboard | User Dashboard page |
| GET | /surveys/new | Survey creation/naming modal |
| GET | /surveys/:id/edit | Survey editor |
| GET | /surveys | Survey list |
| GET | /surveys/:id | Survey |
| GET | /surveys/:id/results | Survey results |
| GET | /login | Login form modal |
| GET | /sign-up | Sign-up form modal |

## API Reference
### Users

| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET  | /users/:id | User details |
| GET | /user-notifications/:id | Notifications for user |
| POST | /sign-up | Store user credentials |
| POST | /login | Log user in |
| PUT | /users/:id | Update user details |
| DELETE | /users/:id | Destroy user |


### Surveys

| Method | URL | Desc. |
|:------:|:---:| :----:|
| POST | /surveys | Create draft survey |
| PATCH | /surveys/:id | Update draft survey | 
| DELETE | /surveys/:id | Delete survey |

