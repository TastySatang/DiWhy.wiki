## `users`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key|
| userName | string | not null|
| email | string | not null, unique|
| hashedPassword | string | not null|
| createdAt | timestamp | not null|
| updatedAt | timestamp | not null| 

* `user` has many `projects`
* `user` has many `comments`

## `projects` 

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key| 
| title | string | not null |
| category | string | |
| imgUrl | string | not null |
| userId | integer | not null, foreign key|
| createdAt | timestamp | not null|
| updatedAt | timestamp | not null| 

* `project` has many `steps`
* `userId` references `users` table

## `steps`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key| 
| index | integer | not null |
| instruction | string | not null |
| projectId | integer | not null |

* `projectId` references `projects` table

## `comments`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key|
| comment | text | not null |
| userId | integer | not null, foreign key|
| projectId | integer | not null, foreign key| 
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 

* `userId` references `users` table
* `projectId` references `projects` table



## `Database schema according to dbdiagrams.io`

[[https://github.com/TastySatang/DiWhy/blob/main/gs/wiki/dbschema2.png]]