# UI
# Service & API
## GET /showtime
* request : -
* response : 200 OK
```javascript
[
	{
		"showtime_id": 1,
		"movie_id": 7,
		"cinema_id": 1,
		"show_language": "EN/TH",
		"show_time": "22:00",
		"show_date": "2017-03-04",
		"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41521",
		"show_theatre": "1",
		"show_system_type": "DIGITAL2D"
	},
	{
		"showtime_id": 4,
		"movie_id": 6,
		"cinema_id": 1,
		"show_language": "EN/TH",
		"show_time": "21:30",
		"show_date": "2017-03-04",
		"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41535",
		"show_theatre": "6",
		"show_system_type": "DIGITAL2D"
	}
]
```
## GET /showtime/movie/{id}
* request : 
```javascript
{
	"movie_id": 7
}
```
* response : 200 OK
```javascript
[
	{
		"showtime_id": 1,
		"movie_id": 7,
		"cinema_id": 1,
		"show_language": "EN/TH",
		"show_time": "22:00",
		"show_date": "2017-03-04",
		"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41521",
		"show_theatre": "1",
		"show_system_type": "DIGITAL2D"
	},
	{
		"showtime_id": 3,
		"movie_id": 7,
		"cinema_id": 2,
		"show_language": "EN",
		"show_time": "21:10",
		"show_date": "2017-03-05",
		"show_movie_link": "http://booking.sfcinemacity.com/visSelectTickets.aspx?cinemacode=9905&txtSessionId=15150&visLang=2",
		"show_theatre": "5",
		"show_system_type": "DIGITAL2D"
	}
]
```

## GET /showtime/cinema/{id}
* request : 
```javascript
{
	"cinema_id": 1
}
```
* response : 200 OK
```javascript
[
	{
		"showtime_id": 4,
		"movie_id": 6,
		"cinema_id": 1,
		"show_language": "EN/TH",
		"show_time": "21:30",
		"show_date": "2017-03-04",
		"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41535",
		"show_theatre": "6",
		"show_system_type": "DIGITAL2D"
	},
	{
		"showtime_id": 8,
		"movie_id": 9,
		"cinema_id": 1,
		"show_language": "EN",
		"show_time": "22:50",
		"show_date": "2017-03-05",
		"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41550",
		"show_theatre": "12",
		"show_system_type": "DIGITAL2D"
	}
]
```

## GET /showtime/?movie_id={id}?cinema_id={id}
* request
```javascript
{
	"movie_id": 1,
	"cinema_id": 2
}
```

* response : 200 OK
```javascript
{
	"showtime_id": 1,
	"movie_id": 4,
	"cinema_id": 1,
	"show_language": "TH/EN",
	"show_time": "20:30",
	"show_date": "2017-03-05",
	"show_movie_link": "http://www.majorcineplex.com/booking/select-tickets.php?sessionId=41555",
	"show_theatre": "9",
	"show_system_type": "DIGITAL2D"
}
```
# Database & Table

![Showtime_ER](https://github.com/up1/soa_group5/blob/master/WikiImage/ER%20Diagram/ER_Showtime.png?raw=true)