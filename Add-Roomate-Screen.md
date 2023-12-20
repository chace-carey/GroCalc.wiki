## UI 

![Add Roomate Screen UI](https://i.imgur.com/axdu89r.png)

## Code 

![Add Roomate Screen Code](https://i.imgur.com/8BfL1Bn.png)

### addFriend function 

![addFriend function ](https://i.imgur.com/9wFGTiF.png)

This function is called to add a friend. It first checks if the user to be added is already a friend. If not, it then checks if there is an incoming friend request from the person being added. If there is an incoming friend request, then the friend request is deleted from the database and both users are added to the other's roomate list. Otherwise, it will add the user's ID to the incoming friend requests of the user they requested. There are also safety checks to ensure that a user can only send one friend request. This code is not secure for production, but serves instead as a Proof of Concept for the purpose of this prototype. We would implement this using Firebase cloud functions if we were publishing the app, but none of us are willing to give Google our credit card for the purpose of this assignment. 