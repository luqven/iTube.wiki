## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed videos and for the User Search feature
+ `GET /api/users/plays` - returns the user video play information and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns video
+ `POST /api/videos` - creates a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - remove a video

### `channels`
+ `GET /api/channels` - returns relevant channels (filtered by `data`/`params`)
+ `GET /api/channels/:id` - returns channel
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - edit a channel
+ `DELETE /api/channels/:id` - remove a channel

### `subcriptions`
+ `GET /api/channels/subcriptions` - returns relevant subcriptions (filtered by `data`/`params`)
+ `GET /api/channels/subcriptions/:id` - returns subscriber
+ `POST /api/channels/subcriptions` - creates a subscriber
+ `PATCH /api/channels/subcriptions/:id` - edit a subscriber
+ `DELETE /api/channels/subcriptions/:id` - remove a subscriber

### `comments`
+ `GET /api/comments/:id` - returns comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment
+ `POST /api/videos/:id/comments` - creates a comment

### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/videos/:video_id/likes` - unlike a video
