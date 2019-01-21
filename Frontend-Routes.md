The components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `SideBar`
    + `Profile`
    + `Channel`
    + `Video`
      + `Comments`
      + `VideoBar`
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar`, `Side Bar`, and `Footer`.

+ `/`
  + `Home`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/profile`
  + `ProlfileIndex`
    + `ProfileIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `ProfileIndex`
    + `ProfileIndexItem`
+ `/videos/new`
  + `VideoForm`
+ `/video/:videoId`
  + `VideShow`
  + `/video/:videoId/comments/new`
    + `CommentForm`
  + `/video/:videoId/comments/:commentId`
    + `CommentShow`
+ `/video/:videoId/edit`
  + `VideoForm`
+ `/channels/new`
  + `ChannelForm`
+ `/channel/:channelId`
  + `ChannelShow`
+ `/channel/:channelId/edit`
  + `ChannelForm`