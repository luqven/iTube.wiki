
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ users will have many videos
+ users will have one channel
+ users will have many `subscriptions`
  
## `videos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `channel_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `videos` will have one 'uploader' through 'channel'
+ `videos` will belong to one `channel`
+ `videos` will have many `likes`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `liked`           | boolean   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `video_id` references `videos`
+ index on `:video_id, unique: true`
+ index on `:user_id
+ `likes` will belong to one `user`
+ `likes` will belong to one `video`

## `plays`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `user`  
+ `video_id` references `videos`
+ index on `[user_id]`
+ index on `[:video_id] unique: true`
+ plays will belong to one `video`
+ plays will belong to one `user`


## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed              |
| `description`     | integer   | not null                       |     
| `owner_id`        | integer   | not null, indexed, unique foreign key |            
| `user_id`         | integer   | not null, indexed, foreign key |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `onwner_id` references `users`
+ index on `[:owner_id`, user_id]
+ will have many `videos`
+ will have many `subscribers` through `subscribed_members`

## `subscriptions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |   
| `user_id`         | integer   | not null, foreign key          |  
| `channel_id`      | integer   | not null, foreign key          |                     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


+ will belong to `subscribed_members` with foreign key `users_id`
+ will belong to 'channel' with foreign key `channel_id`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      |                                |  
| `commenter_id`    | integer   | not null, indexed, foreign key |           
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


+ `user_id` references `users`  
+ `commenter_id` references `users`  
+ index on `:commenter_id, unique: true`
+ will belong to one `user`
+ will belong to one `video`
+ will have many `likes`
