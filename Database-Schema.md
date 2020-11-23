
## Users
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| firstName      | string      | not null   |
| lastName       | string      | not null   |
| email          | string      | not null, unique   |
| hashedPassword | string      | not null |


## Events
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| name           | string      | not null   |
| region         | string      | not null   |
| state          | string      |          |
| lat            | numeric     |          |
| long           | numeric     |          |
| distance       | float       |          |
| startsAt       | dateTime    | not null |
| endsAt         | dateTime    |  not null |
| capacity       | integer     |  not null |
| categoryId     | integer     |  not null, fk, Category.id |


## Tickets
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| price          | string      | not null   |
| userId         | integer     | not null, fk User.id   |
| eventId        | integer     | not null, fk Event.id   |


## Event Categories
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| name           | string      |   |



