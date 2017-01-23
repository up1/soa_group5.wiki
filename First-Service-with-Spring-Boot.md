1. เข้าไป Clone หรือ Download Demo-Service จาก https://github.com/up1/demo-service แตกไฟล์ให้เรียบร้อย

      ![SpringBoot_1](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring1.png)

2. เปิด command line แล้วเปลี่ยน Directory ไปยัง Folder ที่เพิ่งแตกไฟล์ โดยพิมพ์คำสั่ง cd __(Path Directory ของ Folder Demo-Service)__

      ![SpringBoot_2](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring2.png)

3. ทำการ Build Package โดยใช้ Apache Maven โดยการพิมพ์คำสั่ง __mvn clean package__

      ![SpringBoot_3](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring3.png)

4. ซึ่งในการรันคำสั่ง mvn package ในครั้งแรกนั้น Apache Maven จะทำการดาวน์โหลด Library ทั้งหมด จึงต้องรอจนกว่าจะดาวน์โหลดเสร็จทั้งหมด

      ![SpringBoot_4](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring4.png)

5. ทดสอบรัน Demo ซึ่งเป็นการรันตัวไฟลื .jar ที่ได้จากการใช้คำสั่ง mvn clean โดยการพิมพ์คำสั่ง __java -jar target/user-service.jar__ ลงใน command line

      ![SpringBoot_5](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring5.png)

6. ทดสอบ Service โดยเข้าไปที่ http://localhost:9001/user ผ่าน Web Browser หากเป็นดังรูป แสดงว่าถูกต้องเสร็จสมบูรณ์

      ![SpringBoot_6](https://github.com/up1/soa_group5/blob/master/WikiImage/SpringBoot/spring6.png)

___

[กลับสู่หน้า Home](Home)