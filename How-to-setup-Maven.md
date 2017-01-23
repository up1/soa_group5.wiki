1. เข้าเว็บไซต์ https://maven.apache.org/download.cgi เพื่อดาวน์โหลด Apache Maven version 3.3.9

     ![SetupMaven_1](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven1.png)

2. เมื่อดาวน์โหลดเสร็จแล้ว แตกไฟล์ให้เรียบร้อย (คลิ้กขวาที่ไฟล์แล้วเลือก Extract Here) จะได้ Folder ดังรูป

     ![SetupMaven_2](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven2.png)

3. เข้าไปใน Folder apache-maven-3.3.9 แล้ว Copy Path Directory ไว้

     ![SetupMaven_3](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven3.png)

4. ไปที่หน้าต่าง command line ที่เปิดค้างไว้ หลังจากทำขั้นตอน setup JAVA_HOME เสร็จ

     ![SetupMaven_4](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven4.png)

5. พิมพ์คำสั่ง __set MAVEN_HOME=(Path Directory ที่ Copy ไว้)__ ดังรูป

     ![SetupMaven_5](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven5.png)

6. พิมพ์คำสั่ง __set PATH=.;%MAVEN_HOME%\bin;%PATH%__

     ![SetupMaven_6](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven6.png)

7. พิมพ์คำสั่ง __mvn -version__ หากขึ้นดังรูป แสดงว่าถูกต้อง

     ![SetupMaven_7](https://github.com/up1/soa_group5/blob/master/WikiImage/Maven/maven7.png)

___

__***เมื่อเสร็จขั้นตอนที่ 7 แล้ว ไม่ต้องปิด command line ให้ไปทำ [First Service with Spring Boot](First Service with Spring Boot) ต่อ__

[กลับสู่หน้า Home](Home)