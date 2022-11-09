## 1. Signup
  * As a potential new user, I expect that I can register for the website by clicking a button that says 'Signup'
    * The signup modal pops up and I can enter my credentials
    * When I click the 'Signup' button on the modal, I get redirected to the home page
    * If I don't enter proper credential, I expect to see error messages telling me what went wrong

## 2. Login
  * As a registered user, I expect that I can enter my credentials in the login modal and click 'Login' and log in to my account
  * If I make a mistake entering my credentials in the login modal, I expect to see error messages telling me what I did wrong

## 3. DEMO user
  * The DEMO user login let's me try the full functionality of the site before I commit to creating my own account

## 4. Logout
  * As a registered user, I expect to click the 'Logout' button in the navbar to end my session

## 5. Images
  * ### **Create**
    * As a user, I can create a new image with a caption
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Create' button, which redirects me to a new-image modal
    * A 'Create' button on the new-image modal redirects me to the home page where I can see my new image
  * ### **Read**
    * As a user, I can see my images and captions
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Profile' button to see only my images
    * Clicking the 'Home' button let's me see all of the images from the people I follow, including mine
  * ### **Update**
    * As a user, I can edit my images and captions
  * Acceptance Criteria:
    * Requires me to be logged in
    * I expect to click an 'Edit' button that opens a modal where I can edit my image and/or caption
    * Clicking a 'Submit' button takes me back to the home page where I can see my edited image
  * ### **Delete**
    * As a user, I expect that I can delete any image I have shared
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Delete' button
    * I expect to see a modal asking to verify the delete
    * The image should no longer appear in the home page or my list of images
## 6. Comments
* ### **Create**
    * As a user, I can create a new comment on any image
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Comment' button, which redirects me to a new-comment modal
    * A 'Comment' or 'Submit' button on the new-comment modal redirects me to the home page where I can see the image with my comment
  * ### **Read**
    * As a user, I can see my comments along with anyone else's comments on the image
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Profile' button then a 'Comments' button to see only my comments
  * ### **Update**
    * As a user, I can edit my comments
  * Acceptance Criteria:
    * Requires me to be logged in
    * I expect to click an 'Edit' button that opens a modal where I can edit my comment
    * Clicking a 'Submit' button takes me back to the page where I can see the image with my comment
  * ### **Delete**
    * As a user, I expect that I can delete any comment I made
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Delete' button
    * I expect to see a modal asking to verify the delete of the comment
    * The comment should no longer appear on the image
## 7. Likes
* ### **Create**
    * As a user, I can like any image that I see in my feed
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to click a 'Like' button
    * The 'Like' button lights up (turns red) to let me know that I liked the image
  * ### **Read**
    * As a user, I can see that I liked an image
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to see the total number of likes increment when I click 'Like'
  * ### **Update/Delete**
    * As a user, I can edit/delete my likes
  * Acceptance Criteria:
    * Requires me to be logged in
    * I expect to click an 'Like' button to 'unlike' an image I once liked
    * I expect to see the button return to normal and the like total to decrement by one
## 7. Follows
* ### **Create**
    * As a user, I can add people to follow
  * Acceptance criteria:
    * Requires me to be logged in
    * I can click a link to someone else's profile page
    * I expect to click a 'Follow' button
    * I can now see that person's images in my feed
  * ### **Read**
    * As a user, I can see images of people I follow on my home page
  * Acceptance criteria:
    * Requires me to be logged in
    * I expect to see the images of people I follow and I can click on the image to see details, comments, make comments, etc.
  * ### **Update/Delete**
    * As a user, I can unfollow someone I previously followed
  * Acceptance Criteria:
    * Requires me to be logged in
    * I can click a person's name and go to their profile page
    * I expect to click an 'unfollow' button to unfollow them
    * I expect to see the button light up and says 'Follow' in case I change my mind again
