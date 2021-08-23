# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| username       | string     | not null     |
| profile_pic        | text       | nullable     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* email : Unique : true
* username : Unique : true

# Shoulds
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | string     | not null, FK |
| question        | string     | not null     |
| location        | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users table

# Options
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| should_id       | string     | not null, FK |
| content         | text       | not null     |

# Votes
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | integer    | not null, FK |
| should_id       | integer    | not null, FK |
| option_id       | integer    | not null, FK |




BONUS:

#Hashtags
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| should_id       | string     | not null, FK |
| hashtag         | string     | not null, FK |

