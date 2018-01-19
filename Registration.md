## http://sde-user-registration-ws.herokuapp.com/ws/user

`listUsers` Lists all users in the database.

Result:
```json
[{"userId":"1","firstname":"Julia","lastname":"Hermann","email":"julia@gmail.com","birthyear":"1993"},{"userId":"10","firstname":"Jacek","lastname":"Rafaelle","email":"Jacek@gmail.com","birthyear":"1993"}
```
---

`checkUser` `[userId]` Checks if user is in the list of users and returns a text accordingly.

Result:
If registered, 
```
"User is already registered"
```
else creates new user and returns
```
"New user is registered"
```