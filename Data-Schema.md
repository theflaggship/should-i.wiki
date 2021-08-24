# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| username        | string     | not null     |
| profile_pic     | text       | nullable     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* email : Unique : true
* username : Unique : true

# Shoulds / Posts
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null, FK |
| question        | string     | not null     |
| location        | string     | not null     |
| total_vote_count| integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users table

# Options
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| should_id       | integer    | not null, FK |
| content         | text       | not null     |
| vote_count      | integer    | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* should_id references Shoulds table


# Votes
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null, FK |
| option_id       | integer    | not null, FK |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users table
* option_id references Options table

# Comments
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null, FK |
| should_id       | integer    | not null, FK |
| text            | string     | not null     |
| timestamp       | datetime   | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users table
* should_id references Shoulds table

<br/>

BONUS:

# Tags
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| text            | string     | not null, FK |

# Tagged-Shoulds
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| tag_id          | integer    | not null, FK |
| should_id       | integer    | not null, FK |
* should_id references Shoulds table
* tag_id references Tags table

# Followers
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| follower_id     | integer    | not null, FK |
| following_id    | integer    | not null, FK |
* follower_id references Users table
* followeing_id references Users table
