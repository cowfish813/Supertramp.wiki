Welcome to the Supertramp wiki!

named after spirit of Alexander Supertramp

**Users**
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not_null, primary key     |
| username        | string    | not_null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
|                 |           |                           |

* index on username, unique:true
* index on email, unique: true
* index on session_token, unique: true


# Location






