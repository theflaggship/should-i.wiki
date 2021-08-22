# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| email           | string     | not null     |
| user_name       | string     | not null     |
| img_url         | text       | nullable     |
| hashed_password | string     | not null     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* email : Unique : true
* user_name : Unique : true

# Shoulds
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | string     | not null, FK |
| question        | string     | not null     |
| option_one      | text       | not null     |
| option_two      | text       | not null     |
| option_three    | text       | nullable     |
| option_four     | text       | nullable     |
| created_at      | timestamp  | not null     |
| updated_at      | timestamp  | not null     |
* user_id references Users

# Votes
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| user_id         | string     | not null, FK |
| should_id       | string     | not null, FK |
| option_one      | boolean    | nullable     |
| option_two      | boolean    | nullable     |
| option_three    | boolean    | nullable     |
| option_four     | bollean    | nullable     |



BONUS:

#Hashtags
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| should_id       | string     | not null, FK |
| hashtag         | string     | not null, FK |

