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

### DELETE MATCH BY CURRENT USER ID
- Method: DELETE
- Route: /api/mismatches/:userId


## MESSAGES

### SEND MESSAGES BY MISMATCH ID
- Method: POST
- Route: /api/messages/:userId/:mismatchId


## QUESTIONS

### ANSWER/ UPDATE QUESTION BY USER ID
- This route is a PUT because all questions are generated when the User signs up
- Method: PUT
- Route: /api/questions/:userId

