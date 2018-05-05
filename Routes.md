## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users – api/users#index - returns the user information for the User Search feature
* GET /api/users/:id – api/users#show - show the respective user and its respective followees and followers using associations.
* POST /api/users – api/users#create - sign up 
* PATCH /api/users/:id – api/users#update – update the respective user’s profile
* DELETE /api/users/:id – api/users#destroy – deactivate the respective user (bonus)
* (custom) POST /api/users/:id/follows – api/users#follows_create – creates a follow from current user to another user.
* (custom) DELETE /api/users/follows/:id – api/users#follows_destroy – removes the follow from current user to another user.

### session
* POST /api/session – api/sessions#create - log in
* DELETE /api/session/:id – api/sessions#delete - log out 

### images
* GET /api/images/ - api/images#index – returns index of images of followed users
* GET /api/images/:id – api/images#show – show the respective image and its respective likes  and comments using associations
* POST /api/images/ - api/images#create – post a new image
* PATCH /api/images/:id – api/images#update – update the image's caption
* DELETE /api/images/:id – api/images#destroy – delete the image
* (custom) POST /api/images/:id/likes – api/images#likes_create – creates a like for the image from the current_user
* (custom) DELETE /api/images/likes/:id – api/images#likes_destroy – removes a like from the image from the current_user

### comments
* GET /api/comments/ - api/comments#index – returns index of comments for a particular image
* POST /api/comments/ - api/comments#create – post a new comment
* DELETE /api/comments/:id – api/comments#destroy – delete the comment
* (custom) POST /api/comments/:id/likes – api/images#likes_create – creates a like for the comment from the current_user
* (custom) DELETE /api/comments/likes/:id – api/images#likes_destroy – removes a like from the comment from the current_user

### stories (bonus)
* GET /api/stories/ - api/stories#index – returns index of stories for followed users
* GET /api/stories/:id – api/stories#show – show the respective story
* POST /api/stories/ - api/stories#create – post a new story
* DELETE /api/stories/:id – api/stories#destroy – delete the story
* (custom) POST /api/stories/:id/likes – api/stories#likes_create – creates a like for the story from the current_user
* (custom) DELETE /api/stories/likes/:id – api/stories#likes_destroy – removes a like from the story from the current_user


## Frontend Routes
* /login
* /signup
* /users/edit – a user form to edit a user’s profile (bonus)
* /users/password – a password change form to change user’s password (bonus)
* / – feed, homepage 
* /users/:userId – user profile
* /users/:userId/followees 
* /users/:userId/followers
* /images/new – an image form to post a new image
* /images/:imageId – show an image
* /images/:imageId/likes – get all likes associated with the respective image
* /images/:imageId/edit – an image form to edit the image
* /notifications – index of notifications
* /discover - (bonus)
* /users/:userId/activation - (bonus)
* /stories/new – a way to post a new story (bonus)
* /stories/:storiesId – show a story (bonus)