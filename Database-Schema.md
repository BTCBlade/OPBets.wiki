Schema for PostgresQL using Sequelize ORM

![OPBets Database Schema](https://drive.google.com/uc?export=view&id=1SlWtorWiOp1sRbkki3jiWvlKSF3F048w)

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| username       | string         | not null, unique, 20 chars or less |
| email          | string         | not null, unique, 255 chars or less|
| hashedPassword | string         | not null, STRING.BINARY            |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |