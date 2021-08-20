# Fetch Request Routes

## Dynamically Updating Comments

### Creating a comment
* To create a new comment on an answer
> `POST "/answers/:id/comments"`
### Updating a comment
* To update a comment on an answer
> `PUT/PATCH "/answers/:id/comments/:id"`
### Deleting a comment
* To delete a comment on an answer
> `DELETE "/answers/:id/comments/:id"`