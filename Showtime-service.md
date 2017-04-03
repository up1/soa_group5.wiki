## GET showtime/movie/{id}
request
* parameter id of movie

response
* 200 OK
```javascript
{
	"showtime_id": 1,
	"movie_id": 1,
	"cinema_id": 2,
	"show_language": "EN",
	"show_time": "12:40",
	"show_date": "2017-03-05",
	"show_movie_link": "",
	"show_theatre": "",
	"show_system_type": "DIGITAL2D"
}
```

## GET showtime/cinema/{id}
request
* parameter id of cinema

response
* 200 OK
```javascript
{
	"showtime_id": 1,
	"movie_id": 1,
	"cinema_id": 2,
	"show_language": "EN",
	"show_time": "12:40",
	"show_date": "2017-03-05",
	"show_movie_link": "",
	"show_theatre": "",
	"show_system_type": "DIGITAL2D"
}
```

## GET showtime/?movie_id={id}?cinema_id={id}
request
```javascript
{
	"movie_id": 1,
	"cinema_id": 2,
}
```

response
* 200 OK
```javascript
{
	"showtime_id": 1,
	"movie_id": 4,
	"cinema_id": 1,
	"show_language": "EN",
	"show_time": "12:40",
	"show_date": "2017-03-05",
	"show_movie_link": "",
	"show_theatre": "",
	"show_system_type": "DIGITAL2D"
}
```