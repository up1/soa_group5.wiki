# UI

# Service & API
## GET /cinema?cinema_zone=...
* **Request :** 
    * parameter of cinema_zone (east, north, south, west, central, bangkok) 

* **Response :** 200 OK

```javascript
{
	"cinemas": [
		{
			"cinema_id": 1,
			"cinema_group": "major",
			"cinema_name_th": "พารากอน ซีนีเพล็กซ์",
			"cinema_name_en": "Paragon Cineplex",
			"cinema_zone": "bangkok",
			"cinema_tel": "0-2129-4635"
		},
		{
			"cinema_id": 2,
			"cinema_group": "sf",
			"cinema_name_th": "เอส เอฟ เวิล ซิเนม่า เซนทรัลเวิลด์",
			"cinema_name_en": "SF World Cinema CentralWorld",
			"cinema_zone": "bangkok",
			"cinema_tel": "0-2268-8888"
		}
	]
}
```

## GET /cinema?cinema_zone=...?cinema_group=...

* **Request** : 
    * parameter of cinema_zone (east, north, south, west, central, bangkok)  
    * parameter of cinema_group (major, sf)

* **Response** : 200 OK
```javascript
{
	"cinemas": [
		{
			"cinema_id": 1,
			"cinema_group": "major",
			"cinema_name_th": "พารากอน ซีนีเพล็กซ์",
			"cinema_name_en": "Paragon Cineplex",
			"cinema_zone": "bangkok",
			"cinema_tel": "0-2129-4635"
		},
		{
			"cinema_id": 3,
			"cinema_group": "major",
			"cinema_name_th": "ควอเทียร์ ซีเนอาร์ตลเวิลด์",
			"cinema_name_en": "Quartier CineArt",
			"cinema_zone": "bangkok",
			"cinema_tel": "02-2610199"
		}
	]
}
```

____

# Database & Table

![cinema database](https://github.com/up1/soa_group5/blob/master/WikiImage/ER%20Diagram/ER_Cinema.png)
