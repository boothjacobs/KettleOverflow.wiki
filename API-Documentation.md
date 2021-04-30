# API-Routes

## Answers
DELETE (to remove answer)
   * /answers/:id

## Question-Vote
POST (to create new vote--up vs down represented by a Boolean)
   * /questions/:id/upVotes

DELETE (to remove vote)
   * /questions/:id/upVotes

## Answer-Vote
POST (to create new vote)
   * /answers/:id/upVotes

DELETE (to remove vote)
   * /answers/:id/upVotes