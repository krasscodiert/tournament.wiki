# API Routes


## Find Players by Name
- ### Route: GET /find/:query
- ### Return:
``` golang
{
   Found: []string	
} // as json
```
- ### Errors:

## Register
- ### Route: POST /login
- ### Request:
```json
{
  "$schema": "http://json-schema.org/schema#",
  "title": "registerRequest",
  "type": "object",
  "properties": {
    "displayname": {
      "type": "string",
      "description": "Displayname"
    },
    "username": {
      "type": "string",
      "description": "Unique username to login"
    },
    "password": {
      "type": "string",
      "description": "Password"
    }
  }
}
```
- ### Return: string 
"logged in"</br>
"Password wrong"</br>
"No User with this Username"</br>
- ### Errors: Database Errors

