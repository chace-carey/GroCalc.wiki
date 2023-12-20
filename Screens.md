# Welcome

This screen is the default when opening the app. It presents users with the option to sign in or sign out. 

## UI

![Welcome Page UI ](https://i.imgur.com/pL5vt4o.png)
  
## Code

![Welcome Page Code](https://i.imgur.com/DlBYags.png)

***

# Sign in 

Standard sign in screen, allowing users to access their existing accounts. 

## UI

![Sign In Screen UI](https://i.imgur.com/RXYdUPv.png)

## Code 

![Sign in Screen code](https://i.imgur.com/NKxkrzi.png)

### Sign in function 

![Sign in function code](https://i.imgur.com/SPTl55y.png)

The sign in function first attempts user authentication through firebase, printing errors as they occur. It then stores the user credentials locally if the user opted into it. Afterwards, it stores the session details in application state, then generates placeholder data in the backend, if it's the user's first time signing in. 

*** 

# Sign Up 

Standard sign up screen, allowing users to create a new account.

## UI 

![Sign Up Screen UI](https://i.imgur.com/xuDwtEa.png)

## Code 

![Sign Up Screen Code](https://i.imgur.com/uD3WISN.png) 

*** 

# Forgot Password 

Screen where user can reset password, via an emailed one-time link, for an existing account.

## UI

![Forgot Pass Screen UI ](https://i.imgur.com/m6Q6PgO.png)

## Code 

![Forgot Password Screen Code](https://i.imgur.com/CHQo4qP.png)

***

# Choose display name 

This screen is automatically navigated to when a user signs in for the first time. They are prompted to choose a non-unique display name. 

## UI 

![Choose Display Name Screen UI ](https://i.imgur.com/vtntHop.png)

## Code 

![Choose Display Name Code](https://i.imgur.com/i5fxtN3.png)

*** 

# Items 

This is the first screen the user sees after completing the authentication flow. It displays a list of all items belonging to the user and their roomates. Items can be clicked to view details in a separate screen. 

## UI 

![Items Screen UI ](https://i.imgur.com/gjIuoZB.png)

## Code 

![Item Screen Code](https://i.imgur.com/KLmamoS.png)

### refreshItemsCache function 

![refreshItemsCache code](https://i.imgur.com/3zrmL7Y.png)

This function first downloads all items of all roomates from firebase and stores them in a temporary buffer within the application state. The buffer is an array of items represented by tuples, with the left hand as the creation date and the right hand as the item id. The buffer is then sorted so that the newest items will appear at the top. After sorting, the buffer is then converted into a local cache, using the data store called "items," which is what will be used to render the items as a list on the screen. 

*** 

# Add Roomate

The screen where the user can send or accept friend requests, as well as share their GroCalc ID with others so they may be added. This will eventually be refactored to use unique usernames instead of IDs. 

## UI 

![Add Roomate Screen UI](https://i.imgur.com/axdu89r.png)

## Code 

![Add Roomate Screen Code](https://i.imgur.com/8BfL1Bn.png)

### addFriend function 

![addFriend function ](https://i.imgur.com/9wFGTiF.png)

This function is called to add a friend. It first checks if the user to be added is already a friend. If not, it then checks if there is an incoming friend request from the person being added. If there is an incoming friend request, then the friend request is deleted from the database and both users are added to the other's roomate list. Otherwise, it will add the user's ID to the incoming friend requests of the user they requested. There are also safety checks to ensure that a user can only send one friend request. This code is not secure for production, but serves instead as a Proof of Concept for the purpose of this prototype. We would implement this using Firebase cloud functions if we were publishing the app, but none of us are willing to give Google our credit card for the purpose of this assignment. 

*** 

# Add Item  

The screen the user navigates to to add an item, includes parsing and validation. User is able to add themselves and/or any of their roomates to an item. For example, a user might add all roomates and themselves to a communal item such as paper towels, but add only themselves to a personal item of theirs, such as a toothbrush. 

## UI 

![Add Item Screen UI](https://i.imgur.com/jw9Wst4.png)

## Code 

![Add Item Screen Code](https://i.imgur.com/o0NRUZr.png)

### refreshRoomateCache function 

![refreshRoomateCache code ](https://i.imgur.com/HdDr0hS.png)

This function creates a cache of all roomate details in much similar fashion to the refreshItemCache function. This is so all roomates can be displayed and subsequently added and removed from the item in question. 

*** 

# Item Details 

Displays details of a specific item that the user clicked in the items screen. Allows the user to adjust an item's price, quantity, and roomates. Also allows item to be deleted. 

## UI 

![Item Details Screen UI ](https://i.imgur.com/t15KXz1.png)

## Code 

![Item Details Screen Code 1 ](https://i.imgur.com/NWSINFt.png)
![Item Details Screen Code 2 ](https://i.imgur.com/wKClO90.png)

*** 

# Roomate Totals 

Displays portions of grocery bill for which each roomate is responsible, as well as total bill. Currently, tax is not integrated as a feature, and therefore users will have to calculate the tax owed by each roomate to the cardholder. Each roomate's can be clicked to display a breakdown of their total. 

## UI 

![Roomate Totals Screen UI ](https://i.imgur.com/nwWXssU.png)

## Code 

![Roomate Totals Screen Code](https://i.imgur.com/3GeaQ1w.png)

### generateCosts function 

![generateCosts function code ](https://i.imgur.com/o9zzAB2.png)

This function takes each item and maps it to one or more "costs." A cost is a fragment of the total expense of an item that reflects what a single roomate owes for that item. For example, suppose we had an item called "bread" with a quantity of 1, a price of 2, and 2 roomates assigned to it. 2 costs would be generated, 1 for each roomate, and those costs would be for $1 each. This will bring each roomate's total up by $1.

*** 

# Roomate Total Breakdown 

This page is navigated to when a user clicks on a roomate in the roomate totals screen. It shows the breakdown of a roomate's total, displaying the name and amount of each cost assigned to them.

## UI 

![Roomate Breakdown Screen UI ](https://i.imgur.com/QhWVXgZ.png)

## Code 

![Roomate Breakdown Screen Code](https://i.imgur.com/uTYdsqX.png)

