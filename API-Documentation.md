## Authors API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/authors`

* **GET:** Retrieve all author profiles on the server paginated.

* **Query Parameters:**

    * page: the page to return

    * size: the number of authors per page

* Example data returned:
```
{
    "type": "authors",      
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Lara Croft",
            "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "github": "http://github.com/laracroft",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        }
    ]
}
```
**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/authors/login`

* **POST:** Send valid username and password credentials in order to set a cookie with a csrf token for session based authentication. Returns the author profile of the user that logged in.

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/authors/logout`

* **POST:** Clears the cookie containing the csrf token.

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/authors/register`

* **POST:** Send new username and password credentials to create an account on the server. If the server admin has disabled the allow_user_sign_up setting, then the server admin will have to set the user’s account to active before they can login with it.

## Author API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}`

* **GET:** Retrieve the author’s profile.

  * Example data returned:
```
{
    "type":"author",
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "host":"http://127.0.0.1:5454/",
    "displayName":"Lara Croft",
    "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "github": "http://github.com/laracroft",
    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```
* **POST:** Update the author’s profile. Expects to receive a json formatted author profile.

## Post API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}/posts{POST_ID}`

* **GET:** Get the public post.

  * Example data returned:
```
{
   "type":"post",
   "title":"A post title about a post about web dev",    
   "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",
   "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
   "origin":"http://whereitcamefrom.com/posts/zzzzz",
   "description":"This post discusses stuff -- brief",
   "contentType":"text/plain",
   "content":"Some interesting text post.",
   "author":{
	"type":"author",
	"id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"host":"http://127.0.0.1:5454/",
	"displayName":"Lara Croft",
	"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"github": "http://github.com/laracroft",
	"profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
   },
   "categories":["web","tutorial"],
   "count": 1023,
   "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
   "commentsSrc":{
        "type":"comments",
        "page":1,
        "size":5,      
        "post":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",  
        "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
        "comments":[
            {
		  "type":"comment",
                  "author":{
                      "type":"author",
                      "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"Greg Johnson",
                      "github": "http://github.com/gjohnson",
                      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                },
                "comment":"Sick Olde English",
                "contentType":"text/markdown",
                "published":"2015-03-09T13:07:04+00:00",          
                "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c"
            }
        ]
   }
   "published":"2015-03-09T13:07:04+00:00",
   "visibility":"PUBLIC",
   "Unlisted":false
}
```
* **POST:** Update the post. (must be authenticated)

* **DELETE:** Remove the post.

* **PUT:** Create a post with that post_id.

  * **PUT Request with specific post ID:** 
    Generate empty post, server must fill in the author link since that is in the URL as well as fill in the postID. Auto generate source, 
  origin.
* **Creation URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}/posts/`

  * **GET:** Get recent posts of author. (paginated)

  * **POST:** Create a new post but generate a post_id.

**Note:** appending /raw to the end of the URL will return the raw content as byte data.

## Followers API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}/followers`

* **GET:** Get a list of authors who are followers of the specified author.

  * Example data returned:
```
{
    "type": "followers",      
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Lara Croft",
            "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "github": "http://github.com/laracroft",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        }
    ]
}
```    

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}`

* **DELETE:** Removes the chosen author as a follower.

* **PUT:** Adds the chosen author as a follower.

* **GET:** If the author is a follower then returns the followers profile and a 200 status code. If the author is not a follower returns no data and a 404 status code.

## Comments API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{author_id}/posts/{post_id}/comments`

* **GET:** Get all comments on the post.

* **Query Parameters:**
  * page: the page to return
  * size: the number of comments per page

* Example data returned:
```
{
    "type":"comments",
    "page":1,
    "size":5,
    "post":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
    "comments":[
        {
            "type":"comment",
            "author":{
                "type":"author",
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Greg Johnson",
                "github": "http://github.com/gjohnson",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "comment":"Sick Olde English",
            "contentType":"text/markdown",
            "published":"2015-03-09T13:07:04+00:00",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
        }
    ]
}
```
* **POST:** If you post an object of “type”:”comment”, it will add your comment to the post.

## Likes API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{author_id}/inbox/`

* **POST:** Send a like object to the specifies author.

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{author_id}/post/{post_id}/likes`

* **GET:** Get a list of likes from other authors on author_id’s post post_id.

  * Example data returned:
```
{
     "@context": "https://www.w3.org/ns/activitystreams",
     "summary": "Lara Croft Likes your post",         
     "type": "Like",
     "author":{
         "type":"author",
         "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "host":"http://127.0.0.1:5454/",
         "displayName":"Lara Croft",
         "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "github":"http://github.com/laracroft",
         "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
     },
     "object":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
}
```
**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{author_id}/post/{post_id}/comments/{comment_id}/likes`

* **GET:** Get a list of likes from other authors on author_id’s post post_id comment comment_id.

## Liked API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{author_id}/liked`

* **GET:** Returns a list of what public things author_id liked.

  * Example data returned:
```
{
    "type":"liked",
    "items":[
        {
            "@context": "https://www.w3.org/ns/activitystreams",
            "summary": "Lara Croft Likes your post",         
            "type": "Like",
            "author":{
                "type":"author",
                "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "github":"http://github.com/laracroft",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "object":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
        }
    ]
}
```

## Inbox API

**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/author/{AUTHOR_ID}/inbox`

* **POST:** Send a post, like, or follow request to the author.

* **DELETE:** Clear the inbox.

* **GET:** If authenticated, gets a list of posts sent to {AUTHOR_ID}.

  * **Query Parameters:**
    * page: the page to return
    * size: the number of comments per page

  * Example data returned:
```
{
    "type":"inbox",
    "author":"http://127.0.0.1:5454/author/c1e3db8ccea4541a0f3d7e5c75feb3fb",
    "items":[
        {
            "type":"post",
            "title":"A Friendly post title about a post about web dev",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
            "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
            "origin":"http://whereitcamefrom.com/posts/zzzzz",
            "description":"This post discusses stuff -- brief",
            "contentType":"text/plain",
            "content":"Some interesting text post.",
            "author":{
                  "type":"author",
                  "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "host":"http://127.0.0.1:5454/",
                  "displayName":"Lara Croft",
                  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "github": "http://github.com/laracroft",
                  "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "categories":["web","tutorial"],
            "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
            "published":"2015-03-09T13:07:04+00:00",
            "visibility":"FRIENDS",
            "unlisted":false
        },
        {
            "type":"post",
            "title":"DID YOU READ MY POST YET?",       
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/999999983dda1e11db47671c4a3bbd9e",
            "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
            "origin":"http://whereitcamefrom.com/posts/zzzzz",
            "description":"Whatever",
            "contentType":"text/plain",
            "content":"Are you even reading my posts Arjun?",
            "author":{
                  "type":"author",
                  "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "host":"http://127.0.0.1:5454/",
                  "displayName":"Lara Croft",
                  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                  "github": "http://github.com/laracroft",
                  "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "categories":["web","tutorial"],      
            "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
            "published":"2015-03-09T13:07:04+00:00",
            "visibility":"FRIENDS",
            "unlisted":false
        }
    ]
}
```

## Internal Client API
**URL:** `https://cmput404-vgt-socialdist.herokuapp.com/service/internal/feed`

* **GET:** Retrieves all public listed posts on the server.
  * Example data returned:
```
{
   "type":"posts",
   "title":"A post title about a post about web dev",    
   "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",
   "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
   "origin":"http://whereitcamefrom.com/posts/zzzzz",
   "description":"This post discusses stuff -- brief",
   "contentType":"text/plain",
   "content":"Some interesting text post.",
   "author":{
	"type":"author",
	"id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"host":"http://127.0.0.1:5454/",
	"displayName":"Lara Croft",
	"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
	"github": "http://github.com/laracroft",
	"profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
   },
   "categories":["web","tutorial"],
   "count": 1023,
   "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
   "commentsSrc":{
        "type":"comments",
        "page":1,
        "size":5,      
        "post":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e",  
        "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments",
        "comments":[
            {
		"type":"comment",
                "author":{
                      "type":"author",
                      "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"Greg Johnson",
                      "github": "http://github.com/gjohnson",
                      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
             },
             "comment":"Sick Olde English",
             "contentType":"text/markdown",
             "published":"2015-03-09T13:07:04+00:00",          
             "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c"
            }
        ]
   }
   "published":"2015-03-09T13:07:04+00:00",
   "visibility":"PUBLIC",
   "Unlisted":false
}
```