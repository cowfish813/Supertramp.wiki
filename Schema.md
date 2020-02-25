# Welcome to the Supertramp wiki!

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
* has_many reviews
* has_many listings
* has_many bookings


# Listing
| Column Name         | Data Type | Details                    |
|---------------------|-----------|----------------------------|
| id                  | integer   | not null, primary key      |
| name                | string    | not null                   |
| description         | text      | not null                   |
| host id             | integer   | not null                   |
| location coordinate | array     | not null, (x/y coordinate) |
| country             | string    | not null                   |
| area                | string    | not null                   |
| price               | integer   | not null                   |
| capacity            | integer   | not null                   |
| check-in            | integer   | not null                   |
| check-out           | integer   | not null                   |
| capacity            | integer   | not null                   |
| host_id             | integer   | not null, unique           |
| lodging type        | string    | not null                   |
| cancellation policy | string    | not null                   |
| On arrival          | string    | not null                   |
| Minimum_nights      | integer   | not null                   |
* listing belongs to user
* has_many amenities
* has_many activities
* has_many photos
* has_many reviews
* has_many bookings


### Amenities
| Column Name    | Data Type | Details          |
|----------------|-----------|------------------|
| id             | integer   | not null, unique |
| pets           | boolean   | not null         |
| toilets        | boolean   | not null         |
| showers        | boolean   | not null         |
| wi-fi          | boolean   | not null         |
| water          | boolean   | not null         |
| electricity    | boolean   | not null         |
| lighting       | boolean   | not null         |
| phone coverage | integer   | not null         |
| bedding        | boolean   | not null         |
| campfire       | boolean   | not null         |
| ADA_access     | boolean   | not null    |
| cooking        | boolean   | not null    |
| laundry        | boolean   | not null    |
| listing_id     | integer   | not null    |
| parking        | boolean   | not null    |
| foraging       | boolean   | not null         |
* amenities belongs_to listing


### Activities
| Column name        | data-type | details     |
|--------------------|-----------|-------------|
| id                 | integer   | primary key |
| star_gazing        | boolean   | not null    |
| hiking             | boolean   | not null    |
| rock_climbing      | boolean   | not null    |
| wild_life_watching | boolean   | not null    |
| biking             | boolean   | not null    |
| hunting            | boolean   | not null    |
| backpacking        | boolean   | not null    |
| surfing            | boolean   | not null    |
| horseback riding   | boolean   | not null    |
| listing_id         | integer   | not null    |
| snow_sports        | boolean   |  not null   |
* activities belongs_to listing


### Photos
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   |  not null, primary key |
| url         | string    | not null               |
| listing_id  | integer   | not null               |
* belongs_to listing

### Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| author_id   | integer   | not null              |
| listing_id  | integer   | not null              |
| title       | string    | not null              |
| body        | text      | not null              |
| recommended | boolean   | not null              |
* belongs_to user
* belongs_to listing


###Bookings
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| listing_id       | integer   | not null, foreign key |
| user_id          | integer   | not null, foreign key |
| check_in         | datetime  | not null              |
| check_out        | datetime  | not null              |
| number_of_guests | integer   | not null              |
* belongs_to user
* belongs_to listing