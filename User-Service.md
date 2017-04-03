## GET /login
* Request : 
```javascript
{
    "username" : "caliver",
    "password" : "helloworld"
}
```

* Response : 200 OK
```javascript
{
	"username" : "caliver",
	"firstname" : "ali",
	"lastname" : "baba",
	"gender" : "male",
	"birth_date" : "1999/10/30",
	"email" : "abcdefg@gmail.com", 
	"noti_status" : "no", 
	"favourite_list" : [
                     {
                          "movie_id" : 1
                     },
                     {
                          "movie_id" : 3
                     },
                     {
                          "movie_id" : 7
                     },
                     {
                          "movie_id" : 15
                     }
                ]
}
```

## POST /register
```javascript
{
    "username" : "caliver",
    "password" : "helloworld",
    "firstname" : "ali",
    "lastname" : "baba",
    "gender" : "male",
    "birth_date" : "1999/10/30",
    "email" : "abcdefg@gmail.com",
    "noti_status" : "no"
}
```

* Response : 201 Created
```javascript
{
     "status" : "Created"
}
```

## PUT /users/{username}/edits
* Request : 
```javascript
{
     "username" : "caliver",
     "email" : "newemail@somewhere.com",
     "noti_status" : "yes"
}
```

* Response : 200 OK
```javascript
{
     "status" : "Data Updated"
}
```

## PUT /users/{username}/newpasswords
* Request : 
```javascript
{
     "username" : "caliver",
     "old_password" : "helloworld",
     "new_password" : "xxxxxxxxxx"
}
```

* Response : 200 OK
```javascript
{
     "status" : "Password Changed"
}
```

## POST /users/{username}/favourite/{movie_id}
* Request : 
```javascript
{
     "username" : "caliver",
     "movie_id" : 1
}
```

* Response : 201 Created
```javascript
{
     "status" : "Done"
}
```