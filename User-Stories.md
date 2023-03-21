
# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Images.
      * So that I can easily log out to keep my information secure.

## ImageSpace

### Create ImageSpace

* As a logged in user, I want to be able to post new Images.
  * When I'm on the `/new-image` page:
    * I can write and submit a new Image.
      * So that I can share my thoughts and memes with my friends.

### Viewing ImageSpace

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Images.
  * When I'm on the `/images` page:
    * I can view the ten most recently posted Images.
      * So that I can read and interact with the thoughts and memes of my friends.

* As a logged in _or_ logged out user, I want to be able to view a specific Image and its associated Image comments and Image Likes.
  * When I'm on the `/images/:id` page:
    * I can view the content of the Image, as well as the associated Image comments and Image likes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the Image comments.

### Updating Image

* As a logged in user, I want to be able to edit my Images by clicking an Edit button associated with the Image anywhere that Image appears.
  * When I'm on the `/images`, `/images/:id`, or `/users/:id/images` pages:
    * I can click "Edit" to make permanent changes to Images I have posted.
      * So that I can fix any errors I make in my Images.

### Deleting Images

* As a logged in user, I want to be able to delete my Image by clicking a Delete button associated with the Image anywhere that Image appears.
  * When I'm on the `/images`, `/images/:id`, or `/users/:id/images` pages:
    * I can click "Delete" to permanently delete a Image I have posted with a confirmation of deletion menu before deletion.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
     


## Comments

### Create Comment

* As a logged in user, I want to be able to post new comments.
    * I can write and submit a new comment.
      * So that I can share my thoughts and memes with my friends.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a specific Image and its associated Image comments and Image Likes.
  * When I'm on the `/images/:id` page:
    * I can view the content of the Image, as well as the associated Image comments and Image likes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the Image comments.

### Updating Comments

* As a logged in user, I want to be able to edit my Comment by clicking an Edit button associated with the Image anywhere that Image appears.
  * When I'm on the `/images`, `/images/:id`, or `/users/:id/images` pages:
    * I can click "Edit" to make permanent changes to Images I have posted.
      * So that I can fix any errors I make in my Images.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comment by clicking a Delete button associated with the Image anywhere that Image appears.
  * When I'm on the `/images`, `/images/:id`, or `/users/:id/images` pages:
    * I can click "Delete" to permanently delete a Image I have posted with a confirmation of deletion menu before deletion.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


