User Stories for Petsagram

# Users

## Sign up
 - As a new user, I would like to be able to sign up and create a new account, so I can start sharing images and following users I like.

### Acceptance Criteria:
 - When I open the app, I am greeted by a splash page with a login form.
 - Near the bottom of the login form, there is a link to sign up.
 - When I click the signup link, I am brought to a signup form with fields for email, full name, username, and password.
 - When I submit the form with valid data, a new account is created and I am redirected to a public feed showing recent images.
 - When I submit the form with invalid data, I will receive one or more error messages indicating why the data is invalid, and the form will be populated with my previous entries, except for the password field.

## Log In 
 - As a registered user, I want to be able to log in to my account, so that I can share images, like and comment on other user’s images, and follow other users.
### Acceptance Criteria:
 - When I open the app, I am greeted by a splash page with a login form.
 - If I am not logged in, I can look at a user’s profile, but if I attempt to comment or like, a modal will appear prompting me to log in.
On the modal, there will be a link that brings me to the login form.
 - The login form will have fields for a credential (email or username) and a password.
 - When I submit the form with valid data, I will be logged in to my account and redirected to a feed of recent images.
 - When I submit the form with invalid data, I will receive one or more error messages indicating why the data is invalid, and the form will be populated with my previous entries, except for the password field.

## Log Out
 - As a registered and logged-in user, I want to be able to log out of my account, so that no one else with access to the device I am using can use my account.

### Acceptance Criteria:
 - In the nav bar, there will be a dropdown menu, with an option to log out.
 - When I click the logout button, I will be logged out of my account and redirected to the login form page.
---------------------------------------------------------------------------------------------------------------------------------------------------------

# Images/Posts

## Post Image/Post
 - As a user I want to be able to post images/post, I want to be able to share my experiences to the masses.

### Acceptance Criteria:
 - There will be a button on the nav bar so when I click it, it will bring me to the form component that will have the necessary inputs for me to make a post.
 - In the modal or component there will be a button for me to submit my Image/post.
 - The inputs for pictures and bio will be required, if they are left empty error message will appear above the form stating if there are form errors.
 - To exit out of the form page without submitting there will be a home button for me to exit out of the form component.

## View Image/Post
 - As a user I want to be able to see my own as well as other users' images/posts. I want to be able to see what memories that other users are sharing as well as other users can see what memories I am sharing. 

### Acceptance Criteria: 

 - When I am on my homepage I will have a personal photo feed of people I am following as well as a public photo feed of people I can discover that I have yet to follow.
 - I can also navigate into a person's profile page where a grid of pictures will be listed and if I click on one of the pictures, its details page will appear as a modal with its description, picture and comments.

## Edit Image/Post
 - As a user I want to be able to edit my own Images/posts in case I make a mistake or typo.

### Acceptance Criteria:
 - On the details image page, there will be a settings button where it will open a menu with a button to edit.
 - Once clicked on edit it should show up a form that's similar to adding an Image but will have the information already filled out with its information from the database.
 - It will have the same error handling as posting an image.
 - If you no longer want to edit you will click outside of the modal to cancel.

## Delete Image/Post
 - As a user I want to be able to delete Images/posts I have made in case I had accidentally posted the wrong image or just no longer want that post.

### Acceptance Criteria:

 - On the details image page, there will be a settings button where when open there will be a button to delete.
 - When the delete button is clicked a confirm modal will pop up with a button to confirm. 
 - If a user decides to no longer delete a post after clicking on the delete button the will be a button to cancel or a user can click outside of the modal to cancel the confirm modal.
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Likes

## Like Images
 - As a logged in user, I want to like my favorite images.

### Acceptance Criteria:
 - I can see a clickable hollowed heart that is viewable below an image in any list feed. 
 - When I click the heart, the image will be set as liked and the heart becomes filled.

## Unlike Images
 - As a logged in user, I want to unlike my liked images.

### Acceptance Criteria:
 - I can see a clickable filled heart that is viewable below an image in any list feed, if I have like that image.
 - When I click the heart, the image’s liked status is returned to the default status, and the heart will become hollowed.

## View Liked Images
 - As a logged in user, I want to view all of my liked images. 

### Acceptance Criteria:

 - I can view all of my liked images from a favorites folder. 
 - The folder will display a list feed of all images that I have liked and will be indicated with the filled in heart button.

### Logged out user
 - As a logged out user, I can see the opportunity to like favorite images, however I cannot like any images.

### Acceptance Criteria:

 - I can see an empty heart to click and like the image. If I click the heart button I am prompted to login/signup modal.
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Comments

## Post comment/s on am Image/Post

 - As a logged in user, I would like to click on a photo and see an empty text area underneath it where I can type out my comment and submit it.
 - As a logged in user, I would like to add multiple comments if I feel necessary.

### Acceptance Criteria:
 - When viewing from a feed each post will have a text field under it that will have a text field as well as a button to submit
 - When viewing from an Image/Post's detail page on the right where the comments are located, the bottom of the page will have a text area field as well as a submit button to allow users to comment.

## Read comment/s on a photo
 - As a logged-in user, I would like to be able to view the comments that people leave on my posts and other users’ posts, so that I can see their reactions and opinions.

### Acceptance Criteria:

 - Underneath a posted image in the feed, there is a section for comments, where I can read the comments left by other users.
 - On an image’s details page, there is a section for comments to the right, where I can read the comments left by other users.

## Edit comment/s on a photo

 - As a registered and logged-in user, I want to be able to edit a comment that I previously created, so that I can correct any mistakes or clarify what I wrote.

### Acceptance Criteria:

 - There will be an edit button near the comment that I wrote.
 - When I click the edit button, a modal form will appear, prepopulated with the text of my comment.
 - I can edit the content of my comment and click submit to update it.

## Delete comment/s on a photo

 - As a logged in user, I would like to delete comments that I have posted.

### Acceptance Criteria:
 - I can see a delete button that is clearly associated with my posted comment.
 - When I click the button to delete, I should be prompted with a modal form to confirm I want to delete.
 - The confirm modal will ask me if I want to delete, along with buttons that confirm delete, or cancel.
 - If I confirm the delete, my specified comment will be deleted, and dynamically removed from the feed.
 - If I click cancel or click outside of the modal, the modal closes and the comment is not deleted.
---------------------------------------------------------------------------------------------------------------------------------------------------------

# Follows/Feed

## Follow
 - As a logged in user, I would like to able to click Follow button on another user, so I can start seeing their photos in my Following Feed.
 - As a non-logged in user, I would like to be prompted to either sign-up or log-in if I hit the Follow button.

### Acceptance Criteria:
 - If I click Follow, I would get a visual confirmation when the button turns to Unfollow.
 - If I am not logged in, a modal will pop up asking to sign-up or log-in.
 
## Unfollow
 - As a logged in user, I would like to be able to click Unfollow on a user that I am already following, so I can remove their photos from my Following Feed.
 - As a non-logged in user, I would like all accounts to have a Follow button that will prompt me to either sign-up or log-in.

### Acceptance Criteria:
 - If I click Unfollow, I would get a reconfirmation, asking if I am sure to unfollow this person, giving 2 two options of clicking no or yes. 
   - If I click yes, exits out of the modal and the button turns back to Follow.
   - If I click no, exits out of the modal and the button stays Unfollow.
 - If I am not logged in, all Follow buttons will pop up a modal asking to sign-up or log-in.

## Following Feed
 - As a logged in user, I would like for my Following Feed to only consist of photos from people that I follow, no random people and no random public figures.
 - As a non-logged in user, this feed would be inaccessible to me so I would to be prompted to sign-up or log-in

### Acceptance Criteria:
 - Following Feed button should take me to a feed with recent photos from users that I follow.
 - Following Feed button would pop up a modal asking to sign-up or log-in if I am not logged in.
## Public Feed
 - As a logged in user, I would like for the Public Feed button to show any popular public figures’ photos, regardless if I’m following them or not.

### Acceptance Criteria:
 - Public Feed button should take me to a feed that consist of photos from accounts that are public and popular.

 