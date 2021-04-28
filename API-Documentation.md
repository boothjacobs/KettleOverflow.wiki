## API-Routes

### User
POST (to create)
   * /users

PUT (to update)
   * /users/:id


### Questions
POST (to create)
   * /questions

PUT (to update)
   * /questions/:id


### Answers
POST (to create)
   * /answers

PUT (to update)
   * /answers/:id

DELETE (to remove answer)
   * /answers/:id


### Question-Vote
POST (to create new vote)
   * /questions/:id/upVotes

DELETE (to remove vote)
   * /questions/:id/upVotes


### Answer-Vote
POST (to create new vote)
   * /answers/:id/upVotes

DELETE (to remove vote)
   * /answers/:id/upVotes