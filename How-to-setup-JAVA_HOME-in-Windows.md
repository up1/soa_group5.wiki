
1. เปิด command line โดยไปที่ Start > Run > พิมพ์ลงในช่องค้นหาว่า cmd > กด OK จะได้หน้าต่างดังรูป 

   ![SetupJava_1](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java1.png) 

2. พิมพ์คำสั่ง __java -version__ เพื่อตรวจสอบว่าติดตั้ง Java ไว้หรือไม่ หากยังไม่ติดตั้ง ให้ติดตั้งให้เรียบร้อย

    ![SetupJava_2](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java2.png)

3. เข้าไปยัง Directory ที่ติดตั้ง Java ไว้

4. Copy Path Directory ที่ติดตั้ง Java ไว้ เช่น __C:\Program Files (x86)\Java\jdk1.8.0_121__

    ![SetupJava_3](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java3.png)

5. กลับมายังหน้าต่าง command line พิมพ์คำสั่ง __set JAVA_HOME=(Path Directory ที่ Copy ไว้)__ ดังรูป

    ![SetupJava_4](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java4.png)

6. พิมพ์คำสั่ง __set Path=.;%JAVA_HOME%\bin;%PATH%__

    ![SetupJava_5](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java5.png)

7. พิมพ์คำสั่ง __javac -version__ หากขึ้นดังรูป แสดงว่าถูกต้อง

    ![SetupJava_6](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java6.png)


__*****เมื่อทำเสร็จขั้นตอนที่ 7 แล้ว ห้ามปิดหน้าต่าง command line เพราะจะใช้ในการ Setup Maven ต่อ [ไปยังขั้นตอน setup Maven](How to setup Maven)  __ 

__***หากปิดหน้าต่าง command line เมื่อเปิดขึ้นมาใหม่ ต้องทำขั้นตอน 3,4,5 ใหม่ทุกครั้ง__

[กลับสู่หน้า Home](https://github.com/up1/soa_group5/wiki)