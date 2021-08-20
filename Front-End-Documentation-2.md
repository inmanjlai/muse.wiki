

# Creating  

**POST '/signup'**

* user registration to create a new user 

**POST '/login'**

* submit user login to start a new session 

**POST '/questions'**
* submit a new question

**POST '/questions/:id/answers'**

* submit an answer to a specific question id (that would be added to the answer list dynamically) 

**POST '/answers/:id/comments'**

* submit a comment to a specific answers id (that would be added to the comment list dynamically) 

# Reading 

**GET '/questions/:id/answers'**

* returns a JSON of all answers associated to a specific question

**GET '/answers/:id/comments'**

* returns a JSON of all comments associated to a specific answer 


# Updating 

**PUT '/questions/:id'**

* used to edit details of a question dynamically 

**PUT '/answers/:id'**

* used to edit details of an answer dynamically 

**PUT '/comments/:id'**

* used to edit details of a comment dynamically 


# Deleting

**DELETE '/questions/:id'**

* used to remove a question (dynamically) 

**DELETE '/answers/:id'**

* used to remove an answer (dynamically) 

**DELETE '/comments/:id'**

* used to remove a comment from an answer (dynamically)  
