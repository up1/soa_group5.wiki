* สร้าง RESTful API ด้วย stubby4j โดยเข้าไปดาวน์โหลดไฟล์ .jar ที่ [Download](http://search.maven.org/#search%7Cga%7C1%7Cstubby4j)

* สร้างไฟล์ markdown เพื่อใช้ในการทดสอบ ตัวอย้างเช่น 
## get_user_by_id.md
```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:9001"`

## `GET user/`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
   `<```>`
{"id":1,"firstname":"AA\t","lastname":"AAA"}
   `<```>`

## `GET users/`

Get first 10 user.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    `<```>`
[{"id":1,"firstname":"AA\t","lastname":"AAA"},{"id":2,"firstname":"BB","lastname":"BBB"},
{"id":3,"firstname":"CC","lastname":"CCC"},{"id":4,"firstname":"DD","lastname":"DDD"},
{"id":5,"firstname":"EE","lastname":"EEE"},{"id":6,"firstname":"FF","lastname":"FFF"},
{"id":7,"firstname":"GG","lastname":"GGG"},{"id":8,"firstname":"HH","lastname":"HHH"},
{"id":9,"firstname":"JJ","lastname":"JJJ"},{"id":10,"firstname":"II","lastname":"III"}]
    `<```>`
 ```