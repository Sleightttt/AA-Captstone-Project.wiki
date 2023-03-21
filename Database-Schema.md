
![DBBBB AIRBNB (3)](https://user-images.githubusercontent.com/108550097/226667141-705a5352-511d-414e-b4dc-0b75ef8120f5.png)





## Backend Routes
# Users
`GET /api/users/`

Returns the information for all users
`GET /api/users/:id`

Returns the information for one user
Sessions
`GET /api/auth/`

Returns the information for the logged in user
`POST /api/auth/signup`

Signs a new user up
`POST /api/auth/login`

Logs in a user
`DELETE /api/auth/`

Logs out a user
# Images

`GET /api/images/`

Returns the information for all images

`POST /api/images/`

Creates a new image

`POST /api/images/:id`

Returns the information for one image

`PUT /api/images/:id`

Edits the information for one character

`DELETE /api/images/:id`

Deletes a Image

`POST /api/images/:id/comments/`

Creates a new comment for a specific character

# Comments

`POST /api/images/:id`

Creates a comment

`PUT /api/comments/:id`

Edits a comment

`DELETE /api/comments/:id`

Deletes a comment
