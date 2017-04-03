## GET /movie
* Request : -

* Response : 200 OK
```javascript
{
	"movies": [
		{
			"movie_id": 3,
			"movie_name_th": "สเมิร์ฟ หมู่บ้านที่สาบสูญ",
			"movie_name_en": "The Smurfs 3",
			"movie_description": "การกลับมาของเหล่าภูตตัวสีฟ้าที่จะมาป่วน ซึ่งคราวนี้เหล่าสเมิร์ฟจะต้องออกเดินทางเพื่อเข้าไปในหมู่บ้านที่สาบสูญ ก่อนที่พ่อมดช่วยร้ายจะค้นหาเจอ ท่ามกลางการผจญภัยสุดสนุกสนาน พร้อมตัวละครที่คุณคิดถึงจากภาค 1 กลับมาแบบครบเซ็ต ทั้ง ปาป้า สเมิร์ฟ ,สเมิร์ฟเฟ็ตต์,แฮฟฟี่ , คลัมซี่  และ เบรนนี่",
			"movie_release_date": "2017-04-06",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1804/thumb_1804.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1804/cover_1804.jpg",
			"movie_trailer": "https://www.youtube.com/embed/rDInkCjhhjQ",
			"movie_duration": "89",
			"movie_status": "upcoming",
			"directors": [
				{
					"director_id": 3,
					"director_name": "Kelly Asbury"
				}
			],
			"actors": [
				{
					"actor_id": 5,
					"actor_name": "Joe Manganiello"
				},
				{
					"actor_id": 6,
					"actor_name": "Mandy Patinkin"
				}
			]
		},
		{
			"movie_id": 4,
			"movie_name_th": "เชื่อมสมองครองโลก",
			"movie_name_en": "MindGamers",
			"movie_description": "จะเกิดอะไรขึ้นถ้าคุณสามารถร่วมใช้ความสามารถของคนอย่าง สตีเฟ่น ฮอว์กิ้ง บียอนเซ่ ยูเซน โบลท์ หรือใครก็ตามบนโลกใบนี้ สร้างโดยอิงจากทฤษฏีวิทยาศาสตร์ที่กำลังจะเป็นจริงในอนาคตอันใกล้",
			"movie_release_date": "2017-04-06",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1873/thumb_1873.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1873/cover_1873.jpg",
			"movie_trailer": "https://www.youtube.com/embed/JF1rLFCdewU",
			"movie_duration": "99",
			"movie_status": "upcoming",
			"directors": [
				{
					"director_id": 4,
					"director_name": "Andrew Goth"
				}
			],
			"actors": [
				{
					"actor_id": 7,
					"actor_name": "Sam Neill"
				},
				{
					"actor_id": 8,
					"actor_name": "Tom Payne"
				}
			]
		}
	]
}
```

## GET /movie/{movie_status} 
(movie_status = upcoming, now, outdated)
* Request : 
```javascript
{
    "movie_status": "upcoming|now|outdated"
}
```

* Response : 200 OK
```javascript
{
	"movies": [
		{
			"movie_id": 3,
			"movie_name_th": "สเมิร์ฟ หมู่บ้านที่สาบสูญ",
			"movie_name_en": "The Smurfs 3",
			"movie_description": "การกลับมาของเหล่าภูตตัวสีฟ้าที่จะมาป่วน ซึ่งคราวนี้เหล่าสเมิร์ฟจะต้องออกเดินทางเพื่อเข้าไปในหมู่บ้านที่สาบสูญ ก่อนที่พ่อมดช่วยร้ายจะค้นหาเจอ ท่ามกลางการผจญภัยสุดสนุกสนาน พร้อมตัวละครที่คุณคิดถึงจากภาค 1 กลับมาแบบครบเซ็ต ทั้ง ปาป้า สเมิร์ฟ ,สเมิร์ฟเฟ็ตต์,แฮฟฟี่ , คลัมซี่  และ เบรนนี่",
			"movie_release_date": "2017-04-06",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1804/thumb_1804.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1804/cover_1804.jpg",
			"movie_trailer": "https://www.youtube.com/embed/rDInkCjhhjQ",
			"movie_duration": "89",
			"movie_status": "upcoming",
			"directors": [
				{
					"director_id": 3,
					"director_name": "Kelly Asbury"
				}
			],
			"actors": [
				{
					"actor_id": 5,
					"actor_name": "Joe Manganiello"
				},
				{
					"actor_id": 6,
					"actor_name": "Mandy Patinkin"
				}
			]
		},
		{
			"movie_id": 4,
			"movie_name_th": "เชื่อมสมองครองโลก",
			"movie_name_en": "MindGamers",
			"movie_description": "จะเกิดอะไรขึ้นถ้าคุณสามารถร่วมใช้ความสามารถของคนอย่าง สตีเฟ่น ฮอว์กิ้ง บียอนเซ่ ยูเซน โบลท์ หรือใครก็ตามบนโลกใบนี้ สร้างโดยอิงจากทฤษฏีวิทยาศาสตร์ที่กำลังจะเป็นจริงในอนาคตอันใกล้",
			"movie_release_date": "2017-04-06",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1873/thumb_1873.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1873/cover_1873.jpg",
			"movie_trailer": "https://www.youtube.com/embed/JF1rLFCdewU",
			"movie_duration": "99",
			"movie_status": "upcoming",
			"directors": [
				{
					"director_id": 4,
					"director_name": "Andrew Goth"
				}
			],
			"actors": [
				{
					"actor_id": 7,
					"actor_name": "Sam Neill"
				},
				{
					"actor_id": 8,
					"actor_name": "Tom Payne"
				}
			]
		}
	]
}
```
## /movie/{id}

