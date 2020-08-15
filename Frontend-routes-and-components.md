# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `App`
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Homepage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dashboard`
  * `PostIndex`
    * `PostIndexItem`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostForm`
* `/reblog/:postId`
  * `PostForm`
* `/users/:userId`
  * `Profile`
  * `PostIndex`
    * `PostIndexItem`