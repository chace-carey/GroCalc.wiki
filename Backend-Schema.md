# Backend Schema 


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



