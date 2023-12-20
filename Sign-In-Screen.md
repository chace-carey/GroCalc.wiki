## UI

![Sign In Screen UI](https://i.imgur.com/RXYdUPv.png)

## Code 

![Sign in Screen code](https://i.imgur.com/NKxkrzi.png)

### Sign in function 

![Sign in function code](https://i.imgur.com/SPTl55y.png)

The sign in function first attempts user authentication through firebase, printing errors as they occur. It then stores the user credentials locally if the user opted into it. Afterwards, it stores the session details in application state, then generates placeholder data in the backend, if it's the user's first time signing in. 