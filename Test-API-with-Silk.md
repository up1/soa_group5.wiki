
* สร้างไฟล์ markdown เพื่อใช้ในการทดสอบ ตัวอย่างเช่น

##get_user_api_test.md

```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:9001"`

## `GET user/`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    ```
{"id":1,"firstname":"AA\t","lastname":"AAA"}
    ```

## `GET users/`

Get first 10 user.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    ```
[{"id":1,"firstname":"AA\t","lastname":"AAA"},{"id":2,"firstname":"BB","lastname":"BBB"},
{"id":3,"firstname":"CC","lastname":"CCC"},{"id":4,"firstname":"DD","lastname":"DDD"},
{"id":5,"firstname":"EE","lastname":"EEE"},{"id":6,"firstname":"FF","lastname":"FFF"},
{"id":7,"firstname":"GG","lastname":"GGG"},{"id":8,"firstname":"HH","lastname":"HHH"},
{"id":9,"firstname":"JJ","lastname":"JJJ"},{"id":10,"firstname":"II","lastname":"III"}]
    ```
 ```

* ทดสอบ API ที่เขียนไว้ในไฟล์ get_user_api_test.md โดยพิมพ์ `silk -silk.url="<url ของ API>"  <ไฟล์ markdown ที่เขียนอธิบาย API>`

 ![Silk2](https://github.com/up1/soa_group5/blob/master/WikiImage/Silk/Silk2.png)

* หากผลการทดสอบตรงตามที่เขียนในไฟล์ markdown ผลที่ได้จะเป็นดังรูป

 ![Silk3](https://github.com/up1/soa_group5/blob/master/WikiImage/Silk/Silk3.png)

* หากผลการทดสอบไม่ถูกต้อง จะแสดงข้อผิดพลาดระหว่างสิ่งที่เขียนไว้ในไฟล์ markdown กับสิ่งที่ API แสดงผล

 ![Silk4](https://github.com/up1/soa_group5/blob/master/WikiImage/Silk/Silk4.png)