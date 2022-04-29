# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string(3,256) | not null, unique  | 
| username      | string(3,30)  | not null, unique  |
| hashedPassword | string       | not null  |
| createdAt	| timestamp     | not null  |
| updatedAt	| timestamp     | not null  |