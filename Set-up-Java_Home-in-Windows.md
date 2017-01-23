
1. เปิด command line โดยไปที่ Start > Run > พิมพ์ลงในช่องค้นหาว่า cmd > กด OK จะได้หน้าต่างดังรูป 
          ![SetupJava_1](https://github.com/up1/soa_group5/blob/master/WikiImage/JavaHome/java1.png) 

2. พิมพ์คำสั่ง java -version เพื่อตรวจสอบว่าติดตั้ง Java ไว้หรือไม่ หากยังไม่ติดตั้ง ให้ติดตั้งให้เรียบร้อย

2. เข้าไปยัง Directory ที่ติดตั้ง Java ไว้

3. Copy Path Directory ที่ติดตั้ง Java ไว้ เช่น C:\Program Files (x86)\Java\jdk1.8.0_121

4. กลับมายังหน้าต่าง command line พิมพ์คำสั่ง set JAVA_HOME=__(Path Directory ที่ Copy ไว้)__ ดังรูป

5. พิมพ์คำสั่ง set Path=.;%JAVA_HOME%\bin;%PATH%

6. พิมพ์คำสั่ง javac -version หากขึ้นดังรูป แสดงว่าถูกต้อง

__***หากปิดหน้าต่าง command line เมื่อเปิดขึ้นมาใหม่ ต้องทำขั้นตอน 3,4,5 ใหม่ทุกครั้ง__

[Go to Home](https://github.com/up1/soa_group5/wiki)