# User Stories

## Users 

### Sign up

* As a unregistered and unauthorized user, I want to be able to sign up for the website using a sign-in form.
  * When I'm on the /signup page: 
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    *  I would like to be able to enter my email and password on a clearly laid out form.
    *  I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Questions
### Questions
* As any user login/logout, I want to view the 10 most popular questions
  * When I'm on '/' 
    * I want to view the next 10 most popular questions
    * When I clicked on '/questions/:questionId' I want to view that specific question page
    * Each question page has answers, upvotes, downvotes, tags, related questions

### View Questions
* When I'm on '/questions' 
  * I want to view all the questions
  * I should be able to upvote and downvote

### Create Question
* When I'm logged in, I would like to be able to post questions
* When I'm on '/question/new' 
  * I would like to see a new question form 
    * Where i can input the question, any details, and any tags

### Update Question
* When I'm logged in, I would like to be able to edit question that belongs to me
* When I'm on the '/questions/:questionId' 
  * I would like to have the ability to edit questions, edit details and tags

### Delete Question
* When I'm logged in, I would like to be able to delete question that belongs to me
* I would like to Submit a delete request to the '/questions/:questionId' 

## Answers
### Create Answer
* When I'm logged in, I would like to be able to create answer
  * When I'm on '/question/:questionId' 
    * I would like to submit an answer

### View Answer
* When I'm logged in, I would like to be able to view answer to a questions that has been asked
* When i'm on '/question/:questionId/answer'
  * I can view an answers, upvote, downvote, comments

### Update Answer
* When I'm logged in, I would like to be able to edit answer that belongs to me
* When I'm on the '/questions/:questionId/answer' 
  * I would like to have the ability to edit answer

### Delete Answer
* When I'm logged in, I would like to be able to delete answer that belongs to me
* When I'm on the '/questions/:questionId/answer/:aId' 
  * I would like to have the ability to delete answer

## Comments
### Create Comment
* When I'm logged in, I would like to be able to create comment
* When I'm on '/question/:questionId/answer' 
  * I would like to submit an comment

### View Comment
* When I'm logged in, I would like to be able to view comment to a questions that has been asked
* When i'm on '/question/:questionId/answer'
  * I can view an answers, upvote, downvote, comments

### Update Comment
* When I'm logged in, I would like to be able to edit comment that belongs to me
* When I'm on the '/questions/:questionId/answer' 
  * I would like to have the ability to edit comment

### Delete Comment
* When I'm logged in, I would like to be able to delete comment that belongs to me
* When I'm on the '/questions/:questionId/answer/:aId' 
  * I would like to have the ability to delete comment
 

## Tags

### Add a Tag
* When i'm logged in, I would like to be able to add a tag to my question
* When i'm on 'questions/:questionId'
  * I should be able to add a tag to my question to make it easier to categorize

### Update a Tag
* When i'm logged in, I would like to be able to edit a tag on my question
  * When i'm on 'questions/:questionId'
    * I should be able to edit tags on my question to change how it is categorized

### Delete a Tag
* When i'm logged in, I would like to be able to delete a tag from my question
* When i'm on 'questions/:questionId'
  * I should be able to delete a tag from my question




