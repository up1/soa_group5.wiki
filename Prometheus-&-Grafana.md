1. โหลด Prometheus จาก [https://prometheus.io/download/](https://prometheus.io/download/) แล้วทำการแตกไฟล์
2. เพิ่มโค้ดนี้ในไฟล์ pom.xml ของ service          
>```xml
><dependency>
>    <groupId>com.moelholm</groupId>
>    <artifactId>prometheus-spring-boot-starter</artifactId>
>    <version>1.0.1</version>
></dependency>
>```            
3. เปิดไฟล์ prometheus.yml ในโฟลเดอร์ที่แตกไว้ ขึ้นมา เพื่อทำการแก้ไข
>```
>scrape_configs:  
>   - job_name: 'movie-service'  
>    scrape_interval: 5s  
>    metrics_path: '/prometheus'  
>    static_configs:  
>     - targets: ['localhost:9001']   
>```
4. โหลด Grafana จาก [http://docs.grafana.org/installation/windows/](http://docs.grafana.org/installation/windows/) แล้วทำการแตกไฟล์
5. เปิดโฟลเดอร์ bin ของ grafana แล้วรัน grafana-server.exe ขึ้นมา แล้ว log in ด้วย username: admin, password: admin
6. กด add data source
![](https://github.com/up1/soa_group5/blob/master/WikiImage/Grafana/grafana_create_data_source.PNG)
7. name ให้ใส่ data source name ส่วน type ให้เลือก prometheus เสร็จแล้วกด save&test
![](https://github.com/up1/soa_group5/blob/master/WikiImage/Grafana/grafana_data_source.PNG)          
ถ้าไม่มีปัญหาอะไรเกิดขึ้น ก็จะขึ้นว่า success ตามภาพ
