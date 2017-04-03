## PUT /users/{username}/edits
* Request : 
```javascript
{
     "username" : "caliver",
     "email" : "newemail@somewhere.com",
     "noti_status" : "yes",
     "old_password" : "helloworld",
     "new_password" : "xxxxxxxxxx"
}
```

* Response : 200 OK
```javascript
{
     "status" : "User Updated"
}
```