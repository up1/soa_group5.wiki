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