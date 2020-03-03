# Welcome to the Supertramp wiki!

# `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not_null, primary key     |
| username        | string    | not_null, unique |
| email           | string    | not null, unique |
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

# `listings`
| column name         | data Type | details                    |
|---------------------|-----------|----------------------------|
| id                  | integer   | not null, primary key      |
| host_id             | integer   | not null, foreign key      |
| name                | string    | not null                   |
| description         | text      | not null                   |
| lat                 | float     | not null,                  |
| lng                 | float     | not null,                  |
| country             | string    | not null                   |
| area                | string    | not null                   |
| price               | integer   | not null                   |
| capacity            | integer   | not null                   |
| checkin            | integer   | not null                   |
| checkout           | integer   | not null                   |
| capacity            | integer   | not null                   |
| cancellation policy | string    | not null                   |
| on_arrival          | string    | not null                   |
| minimum_nights      | integer   | not null                   |
* index on listings, host_id
* listing belongs to user
* has_many amenities
* has_many activities
* has_many photos
* has_many reviews
* has_many bookings


# `amenities`
| column name    | data type | details          |
|----------------|-----------|------------------|
| id             | integer   | not null, unique |
| listing_id     | integer   | not null, foreign key    |
| pets           | boolean   | not null         |
| toilets        | boolean   | not null         |
| showers        | boolean   | not null         |
| wifi          | boolean   | not null         |
| water          | boolean   | not null         |
| electricity    | boolean   | not null         |
| lighting       | boolean   | not null         |
| bedding        | boolean   | not null         |
| campfire       | boolean   | not null         |
| ada_access     | boolean   | not null    |
| cooking        | boolean   | not null    |
| laundry        | boolean   | not null    |
| parking        | boolean   | not null    |
| foraging       | boolean   | not null         |
* index on amenities, :listing_id
* amenities belongs_to listing

# `activities`
| column name        | data type | details     |
|--------------------|-----------|-------------|
| id                 | integer   | not null, primary key |
| listing_id         | integer   | not null, foreign key    |
| star_gazing        | boolean   | not null    |
| hiking             | boolean   | not null    |
| rock_climbing      | boolean   | not null    |
| wild_life_watching | boolean   | not null    |
| biking             | boolean   | not null    |
| hunting            | boolean   | not null    |
| backpacking        | boolean   | not null    |
| surfing            | boolean   | not null    |
| horseback_riding   | boolean   | not null    |
| snow_sports        | boolean   |  not null   |
* index on activities, :listing_id
* activities belongs_to listing


# photos
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   |  not null, primary key |
| listing_id  | integer   | not null, foreign key               |
| url         | string    | not null               |
* add_index :photos, :listing_id
* belongs_to listing

# reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| listing_id  | integer   | not null, foreign key |
| title       | string    | not null              |
| body        | text      | not null              |
| recommended | boolean   | not null              |
* index on reviews, user_id, listing_id
* belongs_to user
* belongs_to listing


# bookings
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| listing_id       | integer   | not null, foreign key |
| user_id          | integer   | not null, foreign key |
| host_id          | integer   | not null, foreign key |
| check_in         | datetime  | not null              |
| check_out        | datetime  | not null              |
| number_of_guests | integer   | not null              |
* index on bookings, listing_id, user_id, host_id
* belongs_to user
* belongs_to host
* belongs_to listing