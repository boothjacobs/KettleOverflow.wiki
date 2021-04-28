# Database Schema 

***
## `user`

***
| Column Name      | Data Type| details  |
| ----------- | ----------- | -----------|
| id      | integer      |      not null, primary key      |
| username   | string        |   not null         |
| email   | string        |   not null, indexed, unique         |
| hashed password | string | not null |
| created-at   | datetime       |   not null         |
| updated-at   | datetime        |   not null         |

## `questions`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| content     | string    | not null |
| userId      | integer   | not null, foreign key |
| created-at  | datetime  | not null |
| updated-at  | datetime  | not null | 

## `answers`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| content     | string    | not null |
| userId      | integer   | not null, foreign key |
| questionId  | integer   | not null, foreign key |
| created-at  | datetime  | not null | 
| updated-at  | datetime  | not null | 

## `Question voteScore`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| upvote      | boolean   |  not null |
| userId      | integer   | not null, indexed, foreign key |
| questionId  | integer   | indexed, foreign key |

## `Answer voteScore`
***
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| upvote      | boolean   |  not null |
| userId      | integer   | not null, indexed, foreign key |
| answerId    | integer   | indexed, foreign key | 