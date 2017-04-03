# UI

# Service & API
## GET /movie
* **Request :** -

* **Response :** 200 OK
```javascript
{
	"movies": [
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
		},
		{
			"movie_id": 2,
			"movie_name_th": "ชีพอมตะ",
			"movie_name_en": "A Cure For Wellness",
			"movie_description": "ผู้บริหารหนุ่มที่มีไฟถูกส่งตัวไปช่วยซีอีโอบริษัทของเขาจาก “ศูนย์ฟื้นฟูสุขภาพ” ที่ดูสวยงามแต่ลึกลับ ในสถานที่ไกลห่างอย่างเทือกเขาสวิสแอลป์ จากนั้นไม่นานเขาเกิดความสงสัยว่าการบำบัดอย่างน่าอัศจรรย์ของสปาดูไม่ชอบมาพากล เมื่อเขาเริ่มไขความลับที่น่ากลัว เขากลับถูกทดสอบสุขภาพจิตไปด้วย เมื่อเขาพบว่าตัวเองถูกวินิจฉัยว่าเป็นโรคเดียวกับผู้ป่วยคนอื่นที่ต้องมารักษาที่นี่อย่างยาวนาน",
			"movie_release_date": "2017-02-16",
			"movie_poster": "http://www.majorcineplex.com/uploads/movie/1843/thumb_1843.jpg",
			"movie_cover": "http://www.majorcineplex.com/uploads/movie/1843/cover_1843.jpg",
			"movie_trailer": "https://www.youtube.com/embed/JF1rLFCdewU",
			"movie_duration": "147",
			"movie_status": "outdated",
			"directors": [
				{
					"director_id": 2,
					"director_name": "Gore Verbinski"
				}
			],
			"actors": [
				{
					"actor_id": 3,
					"actor_name": "Dane DeHaan"
				},
				{
					"actor_id": 4,
					"actor_name": "Dan Stevens"
				}
			]
		}
	]
}
```

## GET /movie/{movie_status} 
* **Request :** 
```javascript
{
    "movie_status": "upcoming"
}
```

```javascript
{
    "movie_status": "now"
}
```

```javascript
{
    "movie_status": "outdated"
}
```

* **Response :** 200 OK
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
## GET /movie/{id}
* **Request :** 
```javascript
{
    "movie_id" : 1
}
```
* **Response :** 200 OK
```javascript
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
```
____

# Database & Table
![movie database](https://github.com/up1/soa_group5/blob/master/WikiImage/ER%20Diagram/ER_Movie.png)