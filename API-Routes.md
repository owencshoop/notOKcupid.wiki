## USERS
### GET ALL USERS
- Method: GET
- Route: /api/users

### GET ALL DISCOVER USERS BY PREFERENCES
- Method: GET
- Route: /api/users/discover

### UPDATE USER INFO
- Method: PUT
- Route: /api/users/update

### CREATE NEW USER
- Method: POST
- Route: /api/auth/signup

### DELETE USER
- Method: DELETE
- Route: /api/users/

### LOGIN USER
- Method: POST
- Route: /api/auth/login

### LOGOUT USER
- Method: GET
- Route: /api/auth/logout


## DISLIKES

### DISLIKE USER BY ID
- Method: POST
- Route: /api/users/dislikes

### LIKE USER BY ID
- Method: POST
- Route: /api/users/likes

### DELETE DISLIKE USER BY ID
- Method: DELETE
- Route: /api/users/dislikes

### DELETE LIKE USER BY ID
- Method: DELETE
- Route: /api/users/likes


## MISMATCHES
### CREATE A MISMATCH
- Method: POST
- Route: /api/mismatches

### GET MISMATCHES BY CURRENT USER ID
- Method: GET
- Route: /api/mismatches/user/:userId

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
