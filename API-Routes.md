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

## Login
- ### Route: POST /login
- ### Request:
```json
{
  "$schema": "http://json-schema.org/schema#",
  "title": "loginRequest",
  "type": "object",
  "properties": {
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
"logged in"

"Password wrong"

"No User with this Username"

- ### Errors: Database Errors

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
"Username already taken"

"Registered"

- ### Errors: 

Database Errors

UUID Error


