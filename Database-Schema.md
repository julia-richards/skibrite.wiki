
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
| states         | string      |          |
| lat            | bigInt      |          |
| long           | bigInt      |          |
| distance       | string      |          |
| year           | integer     | not null |
| startsAt       | dateTime    | not null |
| endsAt         | dateTime    |  not null |
| categoryId     | integer     |  not null, fk, Category.id |
| capacity       | string      |  fk, playlistId |


## Tickets
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| price          | string      | not null   |
| eventId        | integer     | not null, fk Event.id   |


## Categories
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| categoryName   | string      |   |



