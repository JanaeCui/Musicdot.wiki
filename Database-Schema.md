# `users`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| username    | string    | not null, unique |
| email | string | not null, unique |
| password | binary(hashed) | not null |
| profileImageUrl    | string    | |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* unique: true on `username` and `email`

# `events`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| hostId | integer | not null, foreignKey |
| venueId | integer | not null, foreignKey |
| imageId | integer | not null, foreignKey |
| musicId | integer | not null, foreignKey |
| category | string | not null, foreignKey |
| title | string | not null |
| date | datetime | not null |
| price | integer | not null |
| capacity | integer | not null |
| sescription     | text      | not null |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* `hostId` references `users` table
* `venueId` references `venues` table
* `imageId` references `images` table
* `musicId` references `music` table

# `tickets`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| eventId    | integer | not null, foreignKey |
| userId   | integer | not null, foreignKey |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* `userId` references `users` table
* `evnetId` references `events` table

# `bookmarks`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| eventId    | integer | not null, foreignKey |
| userId   | integer | not null, foreignKey |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* `userId` references `users` table
* `evnetId` references `events` table

# `venues`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| name       | string  | not null            |
| address      | text | not null            |
| city       | string  | not null            |
| state      | string  | not null            |
| zipCode      | string  | not null            |
| lat      | decimal  | not null            |
| lng      | decimal  | not null            |
| created_at  | datetime  | not null            |
| updated-at  | datetime  | not null            |

# `images`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| eventImageUrl       | string  | not null            |
| created_at  | datetime  | not null            |
| updated-at  | datetime  | not null            |
            
# `music`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| title       | string  | not null            |
| eventMusicUrl       | string  | not null            |
| created_at  | datetime  | not null            |
| updated-at  | datetime  | not null            |

