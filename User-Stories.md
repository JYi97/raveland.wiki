# User Stories

## Sign Up / Registration
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
 * When I'm on the /users/register page:
   * I would like to be able to enter my username, email, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
     * So that I can seamlessly access the site's functionality
   * Then I would like to be redirected to the home page to start utilizing application.
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
   * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /users/login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
    * After completion of the log in form I would like to be redirected to the portfolio page.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the /login pages to allow me to visit the site as a guest without signing up or logging in.
  When I'm on /login page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Stories.
      * So that I can easily log out to keep my information secure.

## Create Raves
* When I create an account, I will be able to create new raves

## Viewing Raves
*I want to be able to view raves that I have created on /raves/user/:userId.
  * When I'm on any page with a link to a rave details page:
    * I want to be able to click on a specific rave and taken to the rave page with all associated reviews.
  * When I'm on the /raves/:id page:
    * I can view the name of rave and reviews associated with that rave.
    * So that I can see more specific details about the rave.
    * I can also add, edit, or remove reviews on the rave page.

## Updating Raves
* As a logged in user, I want to be able to edit my raves by clicking an Edit button on the rave details page.
  * When I'm on the rave page:
    * When I click the "Edit" button, I will be taken to a new page with an edit form
    * I can click "Confirm Edit" to make permanent changes to raves I have posted.
      * So that I can fix any mistakes or clarify any confusion.

## Deleting Raves
* As a logged in user, I want to be able to delete my raves by clicking an Delete button on the rave details page.
  * When I'm on the /raves/:id pages:
    * When I click the "Delete" button, I will be taken to a confirm delete rave page.
    * I can click "Confirm Delete" to permanently delete a rave.
      * So that I can no longer see that rave under my raves again.

## Create Reviews
* As a logged in user, I want to be able to create a review.
  * When I'm on the /rave/:id page:
 * When I click the "Add a Review" button an edit form will be shown
    * I can create and submit a new review. 

## Viewing Reviews
* I want to be able to view reviews for raves.
  * When I'm on the /rave/:id page:
    * I can view all reviews associated with the rave.

## Updating Reviews
* As a logged in user, I want to be able to edit a review by clicking an Edit button associated with the review.
  * When I'm on the /folders/:id page:
    * When I click the "Edit" button an edit form will be shown
    * I can click "Confirm Edit" to make permanent changes to a review I have made.
      * So that I can fix any typos or mistakes.

## Deleting Reviews
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review.
  * When I'm on the /raves/:id page:
    * When I click the "Delete" button, I will be taken to a confirm delete page
    * I can click "Confirm Delete" to permanently delete a review I have posted.
      * So that I can stop sharing my experience with other users at a certain rave.