## Server routes

Response structure:
{ error: {}, response: {} }

### auth_controller
- POST /signup
  - Payload: { username, password }
  - Response: { id, username, token } 
- POST /signin
  - Payload: { username, password }
  - Response: { id, username, token }
 
### recipes_controller
- GET /recipe/:id
  - Response should include all the joined tables (name, author, dateadded, description, all ingredients, all nutrition, all directions)
- GET /recipes
  - Query params: { name, author, dateadded, category, rating__gt (etc.), ingredient, calories }
  - Response: array of recipes (name, author, rating, dateadded)
- POST /recipes
   - Payload: { recipeName, description (optional), ingredients: array of strs, directions: array of strs, nutrition: {} (optional), categories: array of strs }
     - Start a transaction
     - Create the recipe
     - Create the ingredients and link them
     - Create the directions and link them
     - Create the categories and link them
     - Create a nutrition obj and link
     - End a transaction
  - Response: recipe obj
- PUT /recipes/:id
  - Payload: { updateObj }
  - Response: { id }
- DELETE /recipes/:id

### user_controller
- GET /user/:id
  - Expects req.params.id
  - Response: UserName, or error
- GET /users
  - Expects nothing
  - Reponse: all UserID, UserName in db
- PUT /user/:id
  - Expects req.body.UserName, req.user.userID
  - Response: delete succeeded, or error
- DELETE /user/:id
  - Expects req.user.userID
  - Response: delete succeeded, or error

### history_controller
- GET /histories
  - Expects req.user.userID
  - Returns [RecipeID, DateOfEntry, Notes] for all entries with UserID from request
- GET /history/:id (recipeid)
  - Expects req.params.id, req.user.userID, req.body.DateOfEntry
  - Response: Notes from database
- POST /history/:id (recipeid)
  - Expects req.params.id, req.user.userID, req.body.Notes
  - Response: insertion succeeded, or error
- PUT /history/:id (recipeid)
  - Expects req.body.Notes, req.params.id, req.user.userID, req.body.DateOfEntry
  - Response: update succeeded, or error
- DELETE /history/:id (recipeid)
  - Expects req.params.id, req.user.userID, req.body.DateOfEntry
  - Response: delete succeeded, or error

### favorites_controller
- GET /favorites
   - Authentication header gets user object from JWT
- GET /favorite
  - Query params are required: { recipeID }
  - Response: obj in database
- POST /favorites
  - Payload { recipeID }
  - Response: obj in database
- DELETE /favorite
  - Payload { recipeID }

### ratings_controller
- GET /ratings
  - Authentication header gets user object from JWT
- POST /ratings
  - Payload { recipeID, rating }
  - Response: obj in database
- PUT /ratings
  - Payload { recipeID, rating }
  - Response: obj in database 
- Delete /ratings
  - Payload { recipeID }
