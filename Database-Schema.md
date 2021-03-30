Schema for PostgresQL using Sequelize ORM

![OPBets Database Schema](https://drive.google.com/uc?export=view&id=1KvOEKGDM1-YjmKyA9MeosDAZRnI1u2Op)

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| username       | string         | not null, unique, 20 chars or less |
| email          | string         | not null, unique, 255 chars or less|
| hashedPassword | string         | not null, STRING.BINARY            |
| balance        | numeric        | not null                           |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

## Wagers

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| initial_odds   | numeric        | not null                           |
| initial_amount | numeric        | not null                           |
| current_amount | numeric        | not null                           |
| initial_partial_fill_amount | numeric    | not null                  |
| liquidityProviderBool | Boolean | not null                           |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |
| created_by_user_id | int        | foreignkey Users.id                |


