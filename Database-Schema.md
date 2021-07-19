# Database Schema

![dbschema](https://i.imgur.com/0DD1AAH.png)
## Users 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | varchar(50) | NOT NULL | |
| name | varchar(50) | NOT NULL | |
| email | varchar(50) | NOT NULL, UNIQUE | |
| hashedPassword | varchar | NOT NULL | |
| bio | text | NOT NULL | |
| profileImg | varchar(50) | | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- hasMany `Plants`
- hasMany `ToDos`
- hasMany `Notes`
​
## Plants
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | varchar(50) | NOT NULL | |
| binomialName | varchar(100) | NOT NULL | |
| imgUrl | varchar(100) | NOT NULL | |
| description | text | NOT NULL | |
| sunRequirements | varchar(50) | NOT NULL | |
| userId | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Users`
- hasMany `ToDos`
- hasMany `Notes`
​
## ToDos
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | FK |
| plantId | integer |  | FK |
| title | varchar(50) | NOT NULL | |
| description | text | NOT NULL | |
| complete | boolean | NOT NULL | |
| dueDate | DATETIME | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Users`
- belongsTo `Plants`
​
## Notes
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| plantId | integer | NOT NULL | FK |
| userId | integer | NOT NULL | FK |
| body | text | NOT NULL | |
| waterFreq | integer | | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
### Sequelize Associations
- belongsTo `Plants`
- belongsTo `Users`