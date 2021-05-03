# User-Facing Routes

***
## `/`

Display most recent questions or highest liked questions based off of filter, as well as log-in or sign-up if needed. Will also have a button to post a question and a search bar.  
 * `GET /`

***
## `/login`

Display a log-in form for user.
 * `GET /users/login`
 * `POST /users/login`

***
## `/logout`

Log the user out and redirect to Home Page.
 * `POST /users/logout`

***
## `/signup`
Display a sign-up form for the user. 
 * `GET /users/signup`
 * `POST /users/signup`
***
As a possible bonus feature, display an "edit profile" form for the user to update their information.
* `GET /users/:id`
* `PUT /users/:id`

***
## `/questions`

Display a post question form for the user and a search bar above all posted questions.
 * `GET /questions`
 * `POST /questions`

***
## `/questions/:id`
Displays a selected question to user, as well as provide an answer form to respond to. If the current user is the owner of that question (or answer), they can edit it.
 * `GET /questions/:id`
 * `PUT /questions/:id`
 * `POST /answers`
 * `PUT /answers/:id`

Features a button to allow a user to delete an answer they've posted.
Also allows the user to upvote/downvote the question or any of the answers corresponding to it. 
 