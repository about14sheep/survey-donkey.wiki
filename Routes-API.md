# Routes/API
Routes and API references

## Routes Reference
### Page Routes
| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | / | Splash page |
| GET | /dashboard | User Dashboard page |
| GET | /surveys/create | Survey creation/naming modal |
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
| GET | /users/:id/notifications | Notifications for user |
| POST | /login | log user in to their account |
| POST | /logout | log user out |
| POST | /users | Store user credentials |
| PATCH | /users/:id | Update user details |
| DELETE | /users/:id | Destroy user |


### Surveys

| Method | URL | Desc. |
|:------:|:---:| :----:|
| POST | /surveys | Create draft survey |
| PATCH | /surveys/:id | Update draft survey | 
| DELETE | /surveys/delete/:id | Delete survey |

