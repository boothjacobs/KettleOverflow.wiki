# API-Routes

## Answers
DELETE (to remove answer)
   * /answers/:id

## Question-Vote
POST (to create new vote--up vs down represented by a Boolean)
   * /questions/:id/votes

DELETE (to remove vote)
   * /questions/:id/votes

## Answer-Vote
POST (to create new vote)
   * /answers/:id/votes

DELETE (to remove vote)
   * /answers/:id/votes