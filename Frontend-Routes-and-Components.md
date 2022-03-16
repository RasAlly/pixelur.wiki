## Frontend Routes and Components

* `/`
  * `home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/new`
  * `PostForm`
* `/posts/:postId`
  * `PostShow`
  * `CommentForm`
  * `CommentIndex`
    * `CommentIndexItem` 
  * `TagIndex`
    * `TagIndexItem` 
  * `VoteComponent`
* `/posts/:postId/edit`
  * `PostForm`
