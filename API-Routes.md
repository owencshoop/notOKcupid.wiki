## USERS
### GET ALL USERS
- Method: GET
- Route: /api/users

### UPDATE USER INFO
- Method: PUT
- Route: /api/users/:userid

### CREATE NEW USER
- Method: POST
- Route: /api/auth/signup

### DELETE USER
- Method: DELETE
- Route: /api/users/:userId

### LOGIN USER
- Method: POST
- Route: /api/auth/login

### LOGOUT USER
- Method: GET
- Route: /api/auth/logout


## DISLIKES

### DISLIKE USER BY ID
- Method: POST
- Route: /api/users/:userID/dislikes

### LIKE USER BY ID
- Method: POST
- Route: /api/users/:userId/likes

### DELETE DISLIKE USER BY ID
- Method: DELETE
- Route: /api/users/:userID/dislikes

### DELETE LIKE USER BY ID
- Method: DELETE
- Route: /api/users/:userID/likes


## MISMATCHES
### CREATE A MISMATCH
- Method: POST
- Route: /api/mismatches

### GET MISMATCHES BY CURRENT USER ID
- Method: GET
- Route: /api/mismatches/:userId

### DELETE MISMATCH BY MISMATCH ID
- Method: DELETE
- Route: /api/mismatches/:mismatchId


## MESSAGES

### SEND MESSAGES BY MISMATCH ID
- Method: POST
- Route: /api/messages/:mismatchId


## QUESTIONS

### ANSWER/ UPDATE QUESTION BY USER ID
- This route is a PUT because all questions are generated when the User signs up
- Method: PUT
- Route: /api/questions/:userId

{
  "/": [
    [
      "GET"
    ], 
    "\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
  ], 
  "/<path:path>": [
    [
      "GET"
    ], 
    "\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
  ], 
  "/api/auth/": [
    [
      "GET"
    ], 
    "\n    Authenticates a user.\n    "
  ], 
  "/api/auth/login": [
    [
      "POST"
    ], 
    "\n    Logs a user in\n    "
  ], 
  "/api/auth/logout": [
    [
      "GET"
    ], 
    "\n    Logs a user out\n    "
  ], 
  "/api/auth/signup": [
    [
      "POST"
    ], 
    "\n    Creates a new user and logs them in\n    "
  ], 
  "/api/auth/unauthorized": [
    [
      "GET"
    ], 
    "\n    Returns unauthorized JSON when flask-login authentication fails\n    "
  ], 
  "/api/docs": [
    [
      "GET"
    ], 
    "\n    Returns all API routes and their doc strings\n    "
  ], 
  "/api/messages/<int:id>": [
    [
      "POST"
    ], 
    null
  ], 
  "/api/mismatches/<int:id>": [
    [
      "DELETE"
    ], 
    null
  ], 
  "/api/mismatches/user/<int:id>": [
    [
      "GET"
    ], 
    null
  ], 
  "/api/questions/<int:id>": [
    [
      "PUT"
    ], 
    null
  ], 
  "/api/users/": [
    [
      "DELETE"
    ], 
    "\n    Delete logged in user\n    "
  ], 
  "/api/users/<int:id>": [
    [
      "GET"
    ], 
    "\n    Query for a user by id and returns that user in a dictionary\n    "
  ], 
  "/api/users/discover": [
    [
      "GET"
    ], 
    null
  ], 
  "/api/users/dislikes": [
    [
      "DELETE"
    ], 
    null
  ], 
  "/api/users/likes": [
    [
      "DELETE"
    ], 
    null
  ], 
  "/api/users/preferences": [
    [
      "PUT"
    ], 
    "\n    Update user discover preferences\n    "
  ], 
  "/api/users/update": [
    [
      "PUT"
    ], 
    "\n    Update user info\n    "
  ]
}
