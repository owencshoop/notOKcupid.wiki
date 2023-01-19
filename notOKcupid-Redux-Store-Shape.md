# notOKcupid Redux Store Shape
````
store = {
  session: {
        user: {
              userData
              }
        },
  discoverUsers: {
        [userId]: {
              userData
             },
        },
  mismatches: {
        [mismatchId]: {
              mismatchData
              },
        },
  allUsers: {
        [userId]: {
              userData
              },
        }
}
````