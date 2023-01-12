## USERS
### GET ALL USERS
- Method: GET
- Route: /api/users


## DISLIKES
### GET DISLIKES BY CURRENT USER ID
- Method: GET
- Route: /api/dislikes/:userId

### DISLIKE USER BY ID
- Method: POST
- Route: /api/dislikes

### LIKE USER BY ID
- Method: DELETE
- Route: /api/dislikes


## MISMATCHES
### CREATE A MATCH
- Method: POST
- Route: /api/mismatches

### GET MISMATCHES BY CURRENT USER ID
- Method: GET
- Route: /api/mismatches/:userId

### DELETE MATCH BY CURRENT USER ID
- Method: DELETE
- Route: /api/mismatches/:userId


## MESSAGES
### GET MESSAGES BY CURRENT USER ID
- Method: GET
- Route: /api/messages/:userId

### SEND MESSAGES BY USER ID
- Method: POST
- Route: /api/messages


## QUESTIONS
### GET ALL QUESTION ANSWERS BY USER ID
- Method: GET
- Route: /api/questions/:userId

### ANSWER QUESTION BY USER ID
- Method: POST
- Route: /api/questions/:userId

### UPDATE QUESTION BY USER ID
- Method: PUT
- Route: /api/questions/:userId