# UI
![](https://github.com/up1/soa_group5/blob/master/WikiImage/Presentation/gmail_template_2014.png)
# Service & API

## GET /notification
* **Request :**
```javascript
{
	"username": "test",
	"noti_status": "yes"
}
```
* **Response :** 200 OK
```javascript
{
	"username": "test",
	"notification": [
		{
			"movie_id": 1
		},
		{
			"movie_id": 3
		}
	]
}
```

## POST /notification
* **Request :**
```javascript
{
	"username": "test",
	"noti_status": "yes",
	"email": "test@gmail.com",
	"movie_id": 1
}

```
***Sent to E-mail

* **Response :** 201 Created
```javascript
{
	"email": "test@gmail.com",
	"fav_movie": [
		{
			"movie_id": 1,
			"movie_name_th": "โฉมงามกับเจ้าชายอสูร",
			"movie_name_en": "Beauty and the Beast",
			"movie_description": " Beauty and the beast ในเวอร์ชั่น Live Action การแสดงของ เอ็มม่า วัตสัน ในบทของ เบลล์ สาวชาวบ้านที่ได้เข้าไปในปราสาทของอสูร เพื่อแลกกับการช่วยชีวิตของพ่อ นอกจากนี้ยังเผยให้เห็นปราสาทและด้านในอีกหลายฉากรวมถึงสกอร์ภาพยนตร์ที่คุ้นเคยจากเวอร์ชั่นอนิเมชั่นในปี 1991",
			"movie_release_date": "2017-03-16",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1712/thumb_1712.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1712/cover_1712.jpg",
			"movie_trailer": "https://www.youtube.com/embed/OvW_L8sTu5E",
			"movie_duration": "129",
			"movie_status": "now",
			"directors": [
				{
					"director_id": 1,
					"director_name": "Bill Condon"
				}
			],
			"actors": [
				{
					"actor_id": 1,
					"actor_name": "Emma Watson"
				},
				{
					"actor_id": 2,
					"actor_name": "Dan Stevens"
				}
			]
		}
	]
}
```