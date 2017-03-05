1. นำ Folder ชื่อ public จาก https://github.com/up1/demo-service/tree/master/user-service มาใส่ใน user-service

   ![CORS](https://github.com/up1/soa_group5/blob/master/WikiImage/CORS/cors_wiki.JPG)

2. Start Service ที่ port 9001

        $cd .\user-service

        $java -jar .\target\user-service.jar

3. ลองเข้าไปที่ `localhost:9001` จะได้ผลดังภาพ

   ![CORS1](https://github.com/up1/soa_group5/blob/master/WikiImage/CORS/cors1.JPG)

4. Start Service ที่ port 9000

        $mvn spring-boot:run -Dserver.port=9000

5. ลองเข้าไปที่ `localhost:9000` จะเห็นว่ามี Error อยู่

   ![CORS2](https://github.com/up1/soa_group5/blob/master/WikiImage/CORS/cors2.JPG)

6. ให้เข้าไปที่ไฟล์ UserController.java แล้วเพิ่มโค้ดดังนี้

        $@CrossOrigin(origins = "*")
   หรือ
        $@CrossOrigin(origins = "http://localhost:9000/")

7. Build แล้ว Run Service ใหม่

8. ลองเข้าไปที่ `localhost:9000` แล้วดูผล

   ![CORS3](https://github.com/up1/soa_group5/blob/master/WikiImage/CORS/cors3.JPG)
___

[กลับสู่หน้า Home](Home)