# User-Facing Routes

***
## `/`

***
Display most recent questions or highest liked questions based off of filter, as well as log-in or sign-up if needed. Will also have a button to post a question.  
 * `GET /`

## `/login`

***
Display a log-in form for user.
 * `GET /users/login`
 * `POST /users/login`

## `/signup`

***
Display a sign-up form for the user. 
 * `GET /users/signup`
 * `POST /users/signup`

## `/questions`

***
Display a question form for the user.

 * `POST /questions`

## `/questions/:id`

***
Displays a selected question to user, as well as provide an answer form to respond to. Also provides the user to upvote/downvote the question or any of the answers corresponding to it. 

 * `GET /questions/:id`
 * `POST /questions/:id/answers`
 * `DELETE /questions/:id/answers`
 * `POST /questions/:id/upVotes`
 * `DELETE /questions/:id/upVotes`
 * `POST /questions/:id/answers/:id/upVotes`
 * `DELETE /questions/:id/answers/:id/upVotes`
 