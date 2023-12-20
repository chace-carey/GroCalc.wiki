## UI 

![Items Screen UI ](https://i.imgur.com/gjIuoZB.png)

## Code 

![Item Screen Code](https://i.imgur.com/KLmamoS.png)

### refreshItemsCache function 

![refreshItemsCahce code](https://i.imgur.com/3zrmL7Y.png)

This function first downloads all items of all roomates from firebase and stores them in a temporary buffer within the application state. The buffer is an array of items represented by tuples, with the left hand as the creation date and the right hand as the item id. The buffer is then sorted so that the newest items will appear at the top. After sorting, the buffer is then converted into a local cache, using the data store called "items," which is what will be used to render the items as a list on the screen. 