# Explanation 

At the root level, users' unique UDs are stored as a key. Bound to each key is a user object with the following members: `email`, `friend_requests`, `items`, `name`, and `roomates`.   
  
The `friend_requests` and `roomates` are both arrays to user unique IDs(UUIDs) where `friend_requests` represents the user's incoming friend requests and `roomates` represents established friendships.  
  
`Items` is a JSON object wherein each key is the name of the item and value is a JSON object with the following properties: 
* `author`: the UUID of the user who created the item
* `created`: creation time of the item, represented in seconds since 1970
* `name`
* `price`: the cost of one of the item
* `qty`: quantity  
* `roomates`: array of UUIDs the author selected to be charged for the item 

# JSON


    {  
      "$schema": "http://json-schema.org/draft-07/schema#",  
      "type": "object",  
      "patternProperties": {  
        "^[a-zA-Z0-9]{28}$": {  
          "type": "object",  
          "properties": {  
            "email": {  
              "type": "string",  
              "format": "email"  
            },  
            "friend_requests": {  
              "type": "string"  
            },  
            "items": {  
              "type": "object",  
              "patternProperties": {  
                "^[a-zA-Z0-9_]+$": {  
                  "type": "object",  
                  "properties": {  
                    "author": {  
                      "type": "string"  
                    },  
                    "created": {  
                      "type": "number"  
                    },  
                    "name": {  
                      "type": "string"  
                    },
                    "price": {  
                      "type": "number"  
                    },  
                    "qty": {  
                      "type": ["number", "string"]  
                    },  
                    "roomates": {  
                      "type": "string"  
                    }  
                  },  
                  "required": ["author", "created", "name", "price", "qty", "roomates"]  
                }  
              }  
            },  
            "name": {  
              "type": "string"  
            },  
            "roomates": {  
              "type": "string"  
            }  
          },  
          "required": ["email", "friend_requests", "items", "name", "roomates"]  
        }  
      }  
    }  



