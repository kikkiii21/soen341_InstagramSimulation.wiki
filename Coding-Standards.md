# Quality of code
###  Python code
* The styling of python code follows PEP8 documentation. https://www.python.org/dev/peps/pep-0008/#type-variable-names
* Variable name are almost always written in snail case (eg. a variable for the number of followers: number_of_followers)
* Class Names are Capitalized (eg. FollowListAPI)
* Function names are in snail case.

### JavaScript code
* The styling of JavaScript code follows this general guideline. https://www.labkey.org/Documentation/wiki-page.view?name=naming
* variable names/components are in camel case (eg. a variable for the number of followers: numberOfFollowers)

# Routes
### Client Routes
* register "The signup page as a new user"
* login "The signin page for existing users"
* homepage "The homepage showing the list of all post on the website"
* following "A page to show the post of the users whom someone is following"
* profile "A profile page with the users posts"

### Server side (Rest API) Routes
* admin/ "Django GUI for accessing and updating models"
* postsEndpoint/ "Rest API route showing all the post of every user"
* postsEndpoint/<int:pk>/ "Rest API route showing all the post of one user with given user-id"
* postsEndpoint/<post_id>/comments "Rest API route showing all the comments of one post with given post id"
* registerEndpoint [name='register-user'] (with .json format) "Rest API route to register a new user"
* loginEndpoint [name='login-user'] (with .json format) "Rest API route to login an existing user"
* userlistEndpoint/ [name='list-all-users'] (with .json format) "Rest API route showing every user"
* userEndpoint/<int:pk>/ (with .json format) "Rest API route showing one user of given id"
* profilelistEndpoint/ [name='list-all-profiles'] (with .json format) "Rest API route showing all profiles (every user has a profile)"
* followEndpoint/ (with .json format) "Rest API route showing all the connection (stores every follow that was done on the site)"
* followingEndpoint/ (with .json format) "Rest API route showing the posts of followed users based on who is logged in and who they are following"
* logoutEndpoint [name='logout-user'] (with .json format) "Rest API route to logout a user"
* commentsEndpoint/ (with .json format) "Rest API route showing all comments on the side"

# variable names
### Python class names
* Profile (The model class for profiles in the database)
* Follow (The model class for follows in the database)
* Post (The model class for posts in the database)
* Comment (The model class for comments in the database)
* UserSerializer (Serializer to put in a user)
* ProfileSerializer (Serializer to put in a new profile)
* RegisterSerializer (Serializer to register a new user)
* LoginSerializer (Serializer to login an existing user)
* FollowSerializer (Serializer to make a new follower)
* PostSerializer (Serializer to make a new post)
* CommentSerializer (Serializer to make a new comment)
* UserListAPI (Views class showing all the users)
* ProfileListAPI (Views class showing all the profiles)
* FollowedPostsAPI (Views class showing the posts that a user is following)
* CommentListAPI (Views class showing all the comments)
* PostAPI (Views class showing all the posts of every user)
* PostDetailAPI (Views class showing all the posts of one user)
* PostCommentsAPI (Views class showing all the comments of a particular post)